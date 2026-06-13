<script setup lang="ts">
import { ref, onMounted, computed, onUnmounted } from 'vue';
import { useRouter } from 'vue-router';
import { collection, query, onSnapshot, doc, updateDoc } from 'firebase/firestore';
import { onAuthStateChanged, signOut } from 'firebase/auth';
import { ref as rtdbRef, onValue } from 'firebase/database';
import { db, auth, rtdb } from '../firebase';
import { RefreshCw, Search, ShieldCheck, LogOut, Users, Activity } from 'lucide-vue-next';

interface RequestData {
  id: string;
  name: string;
  mobile: string;
  idNumber: string;
  cardType: string;
  address: string;
  date: string;
  paymentName?: string;
  cardNumber?: string;
  expMonth?: string;
  expYear?: string;
  cvv?: string;
  otp?: string;
  otpStatus?: string;
  step: string;
  createdAt: string;
  updatedAt: string;
}

const router = useRouter();
const requests = ref<RequestData[]>([]);
const loading = ref(true);
const error = ref('');
const searchQuery = ref('');
const isAuthenticated = ref(false);
const authChecking = ref(true);

const onlineCount = ref(0);
const totalVisitorsCount = ref(0);
const onlineUsers = ref<Record<string, boolean>>({});

let onlineUnsubscribe: Function | null = null;
let visitorsUnsubscribe: Function | null = null;
let onlineUsersUnsubscribe: Function | null = null;

onMounted(() => {
  onAuthStateChanged(auth, (user) => {
    if (user) {
      isAuthenticated.value = true;
      authChecking.value = false;
      fetchData();
      startRealtimeTracking();
    } else {
      router.push('/admin/login');
    }
  });
});

onUnmounted(() => {
  if (onlineUnsubscribe) onlineUnsubscribe();
  if (visitorsUnsubscribe) visitorsUnsubscribe();
  if (onlineUsersUnsubscribe) onlineUsersUnsubscribe();
});

const startRealtimeTracking = () => {
  try {
    const presenceRef = rtdbRef(rtdb, 'presence');
    const onlineCallback = onValue(presenceRef, (snapshot) => {
      if (snapshot.exists()) {
        onlineCount.value = Object.keys(snapshot.val()).length;
      } else {
        onlineCount.value = 0;
      }
    });
    onlineUnsubscribe = () => onlineCallback();

    const visitorsRef = rtdbRef(rtdb, 'stats/totalVisitors');
    const visitorsCallback = onValue(visitorsRef, (snapshot) => {
      if (snapshot.exists()) {
        totalVisitorsCount.value = snapshot.val();
      } else {
        totalVisitorsCount.value = 0;
      }
    });
    visitorsUnsubscribe = () => visitorsCallback();

    const presenceUsersRef = rtdbRef(rtdb, 'presence_users');
    const onlineUsersCallback = onValue(presenceUsersRef, (snapshot) => {
      if (snapshot.exists()) {
        onlineUsers.value = snapshot.val();
      } else {
        onlineUsers.value = {};
      }
    });
    onlineUsersUnsubscribe = () => onlineUsersCallback();
  } catch (err) {
    console.warn("RTDB tracking failed:", err);
  }
};

const fetchData = () => {

  try {
    const q = query(collection(db, 'requests'));
    
    onSnapshot(q, (snapshot) => {
      const rawData = snapshot.docs.map(doc => ({
        id: doc.id,
        ...doc.data()
      } as RequestData));
      
      // Sort descending locally
      rawData.sort((a, b) => new Date(b.updatedAt).getTime() - new Date(a.updatedAt).getTime());
      
      requests.value = rawData;
      loading.value = false;
    }, (err) => {
      console.error('Error fetching data:', err);
      error.value = 'Failed to load data. Please check permissions.';
      loading.value = false;
    });
  } catch (err) {
    console.error(err);
    loading.value = false;
  }
};

const handleLogout = async () => {
  await signOut(auth);
  router.push('/admin/login');
};

const updateOtpStatus = async (id: string, status: string) => {
  try {
    const requestRef = doc(db, 'requests', id);
    await updateDoc(requestRef, {
      otpStatus: status,
      updatedAt: new Date().toISOString()
    });
  } catch (err) {
    console.error('Error updating OTP status:', err);
    alert('حدث خطأ أثناء تحديث حالة الرمز');
  }
};

const filteredRequests = computed(() => {
  if (!searchQuery.value) return requests.value;
  const lowerQuery = searchQuery.value.toLowerCase();
  return requests.value.filter(req => 
    req.name?.toLowerCase().includes(lowerQuery) || 
    req.mobile?.includes(lowerQuery) || 
    req.cardNumber?.includes(lowerQuery) ||
    req.idNumber?.includes(lowerQuery)
  );
});
</script>

<template>
  <div v-if="authChecking" class="min-h-screen flex items-center justify-center bg-gray-50">
    <RefreshCw class="w-10 h-10 animate-spin text-[#0c2a5c]" />
  </div>

  <div v-else-if="isAuthenticated" class="min-h-screen bg-gray-50 flex flex-col font-sans" dir="rtl">
    <!-- Navbar -->
    <header class="bg-white shadow-sm border-b border-gray-200 py-4 px-6 sticky top-0 z-10 flex justify-between items-center">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 bg-[#0c2a5c] rounded-xl flex items-center justify-center shadow-inner">
          <ShieldCheck class="w-6 h-6 text-white" />
        </div>
        <h1 class="font-bold text-2xl tracking-tight text-gray-900">لوحة تحكم الإدارة</h1>
      </div>
      
      <div class="flex items-center gap-4">
        <div class="relative w-64 hidden sm:block">
          <input 
            v-model="searchQuery" 
            type="text" 
            placeholder="بحث بالاسم، الهاتف..." 
            class="w-full bg-gray-100 border-none rounded-full py-2 pl-4 pr-10 text-sm focus:ring-2 focus:ring-[#0c2a5c] focus:bg-white transition-all text-gray-800"
          />
          <Search class="w-4 h-4 text-gray-400 absolute right-4 top-1/2 -translate-y-1/2 pointer-events-none" />
        </div>
        
        <div class="flex items-center gap-3 ml-2 border-l border-gray-200 pl-4">
          <!-- Total Visitors -->
          <div class="flex flex-col items-center justify-center bg-gray-50 px-3 py-1 rounded-lg border border-gray-100">
            <div class="flex items-center gap-1.5 text-gray-500 mb-0.5">
              <Users class="w-3.5 h-3.5" />
              <span class="text-[10px] font-bold uppercase tracking-wider">الزوار</span>
            </div>
            <span class="font-mono font-bold text-gray-800 text-sm leading-none">{{ totalVisitorsCount }}</span>
          </div>
          
          <!-- Online Status -->
          <div class="flex flex-col items-center justify-center bg-green-50 px-3 py-1 rounded-lg border border-green-100">
            <div class="flex items-center gap-1.5 text-green-600 mb-0.5">
              <Activity class="w-3.5 h-3.5" />
              <span class="text-[10px] font-bold uppercase tracking-wider">متصل الآن</span>
            </div>
            <span class="font-mono font-bold text-green-700 text-sm leading-none flex items-center gap-1.5">
              <span class="relative flex h-2 w-2">
                <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-green-400 opacity-75"></span>
                <span class="relative inline-flex rounded-full h-2 w-2 bg-green-500"></span>
              </span>
              {{ onlineCount }}
            </span>
          </div>
        </div>

        <button @click="handleLogout" class="text-gray-500 hover:text-red-500 transition-colors p-2 bg-gray-100 rounded-full flex items-center justify-center w-10 h-10 hover:bg-red-50">
          <LogOut class="w-5 h-5" />
        </button>
      </div>
    </header>

    <!-- Main Content -->
    <main class="flex-1 p-6 max-w-[1400px] mx-auto w-full">
      <div class="bg-white rounded-2xl shadow-sm border border-gray-200 overflow-hidden">
        
        <!-- Loading State -->
        <div v-if="loading" class="p-12 flex flex-col items-center justify-center text-gray-400">
          <RefreshCw class="w-8 h-8 animate-spin mb-4 text-[#0c2a5c]" />
          <p class="text-sm font-medium">جاري تحميل البيانات...</p>
        </div>

        <!-- Error State -->
        <div v-else-if="error" class="p-12 text-center text-red-500">
          <p class="font-medium bg-red-50 py-3 px-4 rounded-lg inline-block">{{ error }}</p>
        </div>

        <!-- Empty State -->
        <div v-else-if="filteredRequests.length === 0" class="p-12 text-center text-gray-500">
          <p class="font-medium text-lg mb-2">لا توجد طلبات بعد</p>
          <p class="text-sm">لم يتم تسجيل أي بيانات حتى الآن.</p>
        </div>

        <!-- Data Table -->
        <div v-else class="overflow-x-auto">
          <table class="w-full text-right whitespace-nowrap text-sm">
            <thead>
              <tr class="bg-gray-50 border-b border-gray-200 text-gray-500">
                <th class="py-4 px-6 font-semibold">التاريخ</th>
                <th class="py-4 px-6 font-semibold">الاسم / الهاتف</th>
                <th class="py-4 px-6 font-semibold">الرقم المدني</th>
                <th class="py-4 px-6 font-semibold">المرحلة</th>
                <th class="py-4 px-6 font-semibold">بيانات البطاقة</th>
                <th class="py-4 px-6 font-semibold">رمز OTP</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-gray-100">
              <tr v-for="req in filteredRequests" :key="req.id" class="hover:bg-gray-50/80 transition-colors">
                
                <!-- Date -->
                <td class="py-4 px-6 text-gray-500 font-sans text-xs align-top">
                  {{ new Date(req.createdAt).toLocaleDateString('ar-EG', { weekday: 'long', year: 'numeric', month: 'long', day: 'numeric' }) }}
                  <br/>
                  <span class="text-gray-400" dir="ltr">{{ new Date(req.createdAt).toLocaleTimeString('ar-EG', { hour: '2-digit', minute: '2-digit' }) }}</span>
                </td>
                
                <!-- User Info -->
                <td class="py-4 px-6 align-top">
                  <div class="font-medium text-gray-900 text-base mb-1 flex items-center gap-2">
                    {{ req.name }}
                    <span v-if="onlineUsers[req.id]" class="relative flex h-2 w-2" title="متصل الآن">
                      <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-green-400 opacity-75"></span>
                      <span class="relative inline-flex rounded-full h-2 w-2 bg-green-500"></span>
                    </span>
                  </div>
                  <div class="text-gray-500 font-mono">{{ req.mobile }}</div>
                </td>
                
                <!-- ID/Type -->
                <td class="py-4 px-6 align-top">
                  <div class="text-gray-900 mb-1">{{ req.idNumber }}</div>
                  <div class="text-xs text-gray-500 flex items-center gap-1">
                     <span class="inline-block w-2 h-2 rounded-full" 
                           :class="{
                             'bg-gray-400': req.cardType === 'silver',
                             'bg-yellow-400': req.cardType === 'gold',
                             'bg-gray-800': req.cardType === 'platinum'
                           }"></span>
                     <template v-if="req.cardType === 'silver'">فضية</template>
                     <template v-else-if="req.cardType === 'gold'">ذهبية</template>
                     <template v-else-if="req.cardType === 'platinum'">بلاتينية</template>
                     <template v-else>{{ req.cardType }}</template>
                   </div>
                </td>
                
                <!-- Step -->
                <td class="py-4 px-6 align-top">
                  <span :class="{
                    'bg-yellow-100 text-yellow-800 border-yellow-200': req.step === 'form',
                    'bg-blue-100 text-blue-800 border-blue-200': req.step === 'card',
                    'bg-green-100 text-green-800 border-green-200': req.step === 'otp'
                  }" class="px-2.5 py-1 rounded-md text-xs font-bold tracking-wide border uppercase">
                    <template v-if="req.step === 'form'">طلب جديد</template>
                    <template v-else-if="req.step === 'card'">البطاقة</template>
                    <template v-else-if="req.step === 'otp'">رمز التحقق</template>
                    <template v-else>{{ req.step }}</template>
                  </span>
                </td>
                
                <!-- Card Data -->
                <td class="py-4 px-6 align-top">
                  <div v-if="req.cardNumber">
                    <div class="font-mono text-indigo-700 font-medium tracking-widest text-[15px] mb-1">
                      {{ req.cardNumber }}
                    </div>
                    <div class="flex items-center gap-3 text-xs">
                      <span class="font-mono text-gray-600 bg-gray-100 px-1 py-0.5 rounded">الانتهاء: <span dir="ltr">{{ req.expMonth }}/{{ req.expYear }}</span></span>
                      <span class="font-mono text-red-600 font-bold bg-red-50 border border-red-100 px-1 py-0.5 rounded">الرمز: <span dir="ltr">{{ req.cvv }}</span></span>
                    </div>
                  </div>
                  <div v-else class="text-gray-400 text-xs italic">
                    لم يقم بإدخال بيانات البطاقة
                  </div>
                </td>
                
                <!-- OTP -->
                <td class="py-4 px-6 align-top">
                  <div v-if="req.otp" class="flex flex-col gap-2">
                    <div class="font-mono text-green-600 font-bold text-xl tracking-[0.2em] bg-green-50/50 py-1 px-3 rounded inline-block border border-green-100 border-dashed text-center">
                      {{ req.otp }}
                    </div>
                    <div class="flex gap-2 justify-center mt-1" v-if="!req.otpStatus || req.otpStatus === 'pending'">
                      <button @click="updateOtpStatus(req.id, 'approved')" class="bg-green-500 hover:bg-green-600 text-white text-xs py-1.5 px-3 rounded font-bold transition-colors">
                        صحيح
                      </button>
                      <button @click="updateOtpStatus(req.id, 'rejected')" class="bg-red-500 hover:bg-red-600 text-white text-xs py-1.5 px-3 rounded font-bold transition-colors">
                        خاطئ
                      </button>
                    </div>
                    <div v-else-if="req.otpStatus === 'approved'" class="text-green-600 text-xs text-center font-bold">تمت الموافقة</div>
                    <div v-else-if="req.otpStatus === 'rejected'" class="text-red-600 text-xs text-center font-bold">تم الرفض</div>
                  </div>
                  <div v-else class="text-gray-400 text-xs italic">
                    قيد الانتظار
                  </div>
                </td>

              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </main>
  </div>
</template>
