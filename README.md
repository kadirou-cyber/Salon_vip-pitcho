<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نظام طابور صالون الحلاقة - Vip Pitcho</title>
  <style>
    body { font-family: Tahoma, Arial, sans-serif; background: #f4f6f9; margin: 0; padding: 16px; color: #222; }
    .container { max-width: 480px; margin: auto; background: #fff; padding: 20px; border-radius: 12px; box-shadow: 0 4px 12px rgba(0,0,0,0.08); }
    h2 { text-align: center; color: #1a202c; margin-top: 0; }
    input, select, button { width: 100%; padding: 12px; margin: 8px 0; border-radius: 8px; border: 1px solid #ccc; box-sizing: border-box; font-size: 16px; }
    button { background: #1e293b; color: #fff; border: none; cursor: pointer; font-weight: bold; }
    button:hover { background: #334155; }
    .btn-success { background: #16a34a; }
    .btn-danger { background: #dc2626; }
    .card { background: #f8fafc; border: 1px solid #e2e8f0; padding: 12px; border-radius: 8px; margin-top: 10px; }
    .ticket-box { text-align: center; background: #ecfdf5; border: 2px dashed #10b981; padding: 16px; border-radius: 10px; margin-top: 15px; }
    .ticket-num { font-size: 32px; font-weight: bold; color: #059669; }
    .tabs { display: flex; gap: 8px; margin-bottom: 16px; }
    .tabs button { flex: 1; background: #e2e8f0; color: #1e293b; }
    .tabs button.active { background: #1e293b; color: #fff; }
    .hidden { display: none; }
  </style>
</head>
<body>

<div class="container">
  <div class="tabs">
    <button id="tab-customer" class="active" onclick="switchTab('customer')">حجز دور (زبون)</button>
    <button id="tab-barber" onclick="switchTab('barber')">لوحة الحلاق</button>
  </div>

  <!-- قسم الزبون -->
  <div id="customer-section">
    <h2>احجز دورك في الصالون</h2>

    <div id="step-1">
      <input type="text" id="cust-name" placeholder="الاسم الكامل" required />
      <input type="tel" id="cust-phone" placeholder="رقم الهاتف (مثال: +213550123456)" required />
      <select id="cust-service">
        <option value="حلاقة شعر">حلاقة شعر</option>
        <option value="حلاقة لحية">حلاقة لحية</option>
        <option value="شعر + لحية">شعر + لحية</option>
      </select>
      <div id="recaptcha-container"></div>
      <button onclick="sendOTP()">إرسال رمز التأكيد عبر SMS</button>
    </div>

    <div id="step-2" class="hidden">
      <p>أدخل الرمز المرسل إلى هاتفك:</p>
      <input type="number" id="otp-code" placeholder="رمز التحقق (6 أرقام)" />
      <button class="btn-success" onclick="verifyOTP()">تأكيد الدخول للطابور</button>
    </div>

    <div id="ticket-result" class="ticket-box hidden">
      <div>تم تأكيد دورك بنجاح! رمز التذكرة:</div>
      <div class="ticket-num" id="my-ticket-code">A-001</div>
      <p id="queue-position">عدد المنتظرين قبلك: 0</p>
    </div>

    <div class="card">
      <strong>الطابور الحالي (<span id="waiting-count">0</span> منتظر):</strong>
      <div id="public-queue-list"></div>
    </div>
  </div>

  <!-- قسم الحلاق -->
  <div id="barber-section" class="hidden">
    <h2>إدارة الطابور والعملاء</h2>
    <div id="barber-login">
      <input type="password" id="barber-pin" placeholder="أدخل الرمز السري للحلاق (افتراضي: 1234)" />
      <button onclick="unlockBarber()">دخول</button>
    </div>

    <div id="barber-panel" class="hidden">
      <div id="barber-queue-list"></div>
      <hr />
      <h3>سجل عملاء المحل</h3>
      <div id="customers-list"></div>
    </div>
  </div>
</div>

<!-- مكتبات Firebase -->
<script type="module">
  import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
  import { getAuth, RecaptchaVerifier, signInWithPhoneNumber } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-auth.js";
  import {
    getFirestore, collection, addDoc, doc, setDoc, updateDoc,
    query, where, orderBy, onSnapshot, serverTimestamp, increment, getDocs
  } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

  const firebaseConfig = {
    apiKey: "AIzaSyBKuVb1BU8-qA_YtY6cvz_2-VUgsQUFcT0",
    authDomain: "vip-pitcho-6f91f.firebaseapp.com",
    projectId: "vip-pitcho-6f91f",
    storageBucket: "vip-pitcho-6f91f.firebasestorage.app",
    messagingSenderId: "667458877703",
    appId: "1:667458877703:web:f5b068a9c4d335aa62eda2",
    measurementId: "G-KZZ56TP0QZ"
  };

  const app = initializeApp(firebaseConfig);
  const auth = getAuth(app);
  auth.languageCode = 'ar';
  const db = getFirestore(app);

  let confirmationResult = null;
  let currentBookingId = null;

  window.recaptchaVerifier = new RecaptchaVerifier(auth, 'recaptcha-container', {
    size: 'invisible'
  });

  window.sendOTP = async () => {
    const name = document.getElementById('cust-name').value.trim();
    const phone = document.getElementById('cust-phone').value.trim();
    if (!name || !phone.startsWith('+')) {
      alert('يرجى إدخال الاسم ورقم الهاتف بالصيغة الدولية مثل +213...');
      return;
    }

    try {
      confirmationResult = await signInWithPhoneNumber(auth, phone, window.recaptchaVerifier);
      document.getElementById('step-1').classList.add('hidden');
      document.getElementById('step-2').classList.remove('hidden');
    } catch (error) {
      alert('خطأ في إرسال الرسالة: ' + error.message);
    }
  };

  window.verifyOTP = async () => {
    const code = document.getElementById('otp-code').value.trim();
    const name = document.getElementById('cust-name').value.trim();
    const phone = document.getElementById('cust-phone').value.trim();
    const service = document.getElementById('cust-service').value;

    try {
      await confirmationResult.confirm(code);

      const snap = await getDocs(collection(db, "bookings"));
      const ticketNumber = "A-" + String(snap.size + 1).padStart(3, '0');

      const docRef = await addDoc(collection(db, "bookings"), {
        ticketCode: ticketNumber,
        customerName: name,
        customerPhone: phone,
        serviceName: service,
        status: "waiting",
        createdAt: serverTimestamp()
      });
      currentBookingId = docRef.id;

      const customerRef = doc(db, "customers", phone);
      await setDoc(customerRef, {
        name: name,
        phone: phone,
        visitsCount: increment(1),
        lastVisit: serverTimestamp()
      }, { merge: true });

      document.getElementById('step-2').classList.add('hidden');
      document.getElementById('ticket-result').classList.remove('hidden');
      document.getElementById('my-ticket-code').innerText = ticketNumber;

    } catch (error) {
      alert('الرمز غير صحيح: ' + error.message);
    }
  };

  const q = query(collection(db, "bookings"), where("status", "in", ["waiting", "serving"]), orderBy("createdAt", "asc"));
  onSnapshot(q, (snapshot) => {
    const publicList = document.getElementById('public-queue-list');
    const barberList = document.getElementById('barber-queue-list');
    publicList.innerHTML = '';
    barberList.innerHTML = '';

    let waitingCount = 0;
    let index = 0;

    snapshot.forEach((docSnap) => {
      const data = docSnap.data();
      const id = docSnap.id;
      if (data.status === 'waiting') waitingCount++;

      if (id === currentBookingId) {
        document.getElementById('queue-position').innerText =
          data.status === 'serving' ? 'دورك الآن! تفضل إلى الكرسي' : `عدد المنتظرين قبلك: ${index}`;
      }
      index++;

      const statusText = data.status === 'serving' ? '🟢 على الكرسي حالياً' : '⏳ في الانتظار';

      publicList.innerHTML += `
        <div class="card">
          <strong>${data.ticketCode}</strong> - ${data.customerName} (${data.serviceName})<br/>
          <small>${statusText}</small>
        </div>
      `;

      barberList.innerHTML += `
        <div class="card">
          <strong>${data.ticketCode}</strong> | ${data.customerName} (${data.customerPhone})<br/>
          الخدمة: ${data.serviceName} - <strong>${statusText}</strong><br/>
          <button onclick="updateStatus('${id}', 'serving')">استدعاء للكرسي</button>
          <button class="btn-success" onclick="updateStatus('${id}', 'done')">إنهاء الحلاقة</button>
          <button class="btn-danger" onclick="updateStatus('${id}', 'cancelled')">إلغاء</button>
        </div>
      `;
    });

    document.getElementById('waiting-count').innerText = waitingCount;
  });

  window.updateStatus = async (id, newStatus) => {
    await updateDoc(doc(db, "bookings", id), { status: newStatus });
  };

  onSnapshot(collection(db, "customers"), (snap) => {
    const custList = document.getElementById('customers-list');
    custList.innerHTML = '';
    snap.forEach((d) => {
      const c = d.data();
      custList.innerHTML += `<div class="card">👤 <strong>${c.name}</strong> | ${c.phone} | الزيارات: ${c.visitsCount || 1}</div>`;
    });
  });

  window.switchTab = (tab) => {
    document.getElementById('customer-section').classList.toggle('hidden', tab !== 'customer');
    document.getElementById('barber-section').classList.toggle('hidden', tab !== 'barber');
    document.getElementById('tab-customer').classList.toggle('active', tab === 'customer');
    document.getElementById('tab-barber').classList.toggle('active', tab === 'barber');
  };

  window.unlockBarber = () => {
    if (document.getElementById('barber-pin').value === '1234') {
      document.getElementById('barber-login').classList.add('hidden');
      document.getElementById('barber-panel').classList.remove('hidden');
    } else {
      alert('الرمز السري غير صحيح');
    }
  };
</script>

</body>
</html>
