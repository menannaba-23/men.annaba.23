<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>حركة الوفاق الوطني - مكتب عنابة</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Tajawal', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #1e3c2c 0%, #2a5a3a 100%);
            color: #333;
            line-height: 1.6;
        }
        .hero {
            background: url('https://via.placeholder.com/1920x400?text=خلفية+الوفاق') center/cover no-repeat;
            position: relative;
            background-size: cover;
            padding: 2rem 1rem;
            text-align: center;
            border-bottom: 5px solid #d4af37;
        }
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
        }
        .hero-content {
            position: relative;
            z-index: 2;
        }
        .logo {
            max-width: 130px;
            background: white;
            border-radius: 50%;
            padding: 10px;
            margin-bottom: 15px;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
        }
        h1 {
            color: white;
            font-size: 2rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.5);
        }
        .subtitle {
            color: #f0f0f0;
            font-size: 1.2rem;
        }
        .container {
            max-width: 1200px;
            margin: auto;
            padding: 2rem 1rem;
            background: #fff;
            border-radius: 20px 20px 0 0;
            margin-top: -30px;
            position: relative;
            z-index: 3;
            box-shadow: 0 -5px 20px rgba(0,0,0,0.1);
        }
        .social-links {
            text-align: center;
            margin: 20px 0;
        }
        .btn {
            display: inline-block;
            padding: 10px 20px;
            margin: 5px;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            transition: 0.3s;
        }
        .btn-facebook {
            background: #3b5998;
            color: white;
        }
        .btn-email {
            background: #dd4b39;
            color: white;
        }
        .btn-primary {
            background: #2a5a3a;
            color: white;
            border: none;
            cursor: pointer;
        }
        .btn-primary:hover {
            background: #1e3c2c;
        }
        .btn-outline {
            background: transparent;
            border: 2px solid #2a5a3a;
            color: #2a5a3a;
        }
        .card {
            background: #f9f9f9;
            border-radius: 15px;
            padding: 1rem;
            margin-bottom: 1rem;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            transition: 0.3s;
        }
        .card:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1rem;
        }
        .badge {
            background: #d4af37;
            color: #1e3c2c;
            padding: 4px 8px;
            border-radius: 20px;
            font-size: 0.8rem;
            font-weight: bold;
            display: inline-block;
            margin-top: 8px;
        }
        form input, form textarea {
            width: 100%;
            padding: 10px;
            margin: 8px 0;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-family: inherit;
        }
        hr {
            margin: 2rem 0;
        }
        .member-area {
            background: #eef5ee;
            padding: 1.5rem;
            border-radius: 20px;
            margin-top: 2rem;
        }
        .member-login {
            background: white;
            padding: 1rem;
            border-radius: 15px;
            margin-bottom: 1rem;
        }
        .hidden {
            display: none;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            margin: 1rem 0;
        }
        th, td {
            border: 1px solid #ddd;
            padding: 8px;
            text-align: right;
        }
        th {
            background: #2a5a3a;
            color: white;
        }
        .action-btn {
            background: #f0f0f0;
            border: none;
            padding: 5px 10px;
            margin: 2px;
            border-radius: 5px;
            cursor: pointer;
        }
        .delete-btn { background: #ffdddd; color: #b00; }
        .edit-btn { background: #ddffdd; color: #060; }
        @media (max-width: 768px) {
            .grid { grid-template-columns: 1fr; }
            h1 { font-size: 1.5rem; }
        }
    </style>
</head>
<body>

<div class="hero">
    <div class="hero-content">
        <img src="https://via.placeholder.com/150?text=شعار+الوفاق" alt="شعار الحزب" class="logo">
        <h1>حركة الوفاق الوطني</h1>
        <div class="subtitle">المكتب الولائي - عنابة</div>
    </div>
</div>

<div class="container">
    <div class="social-links">
        <a href="https://www.facebook.com/men.annnaba.23" target="_blank" class="btn btn-facebook">فيسبوك</a>
        <a href="mailto:alwifakannaba@gmail.com" class="btn btn-email">البريد الإلكتروني</a>
    </div>

    <h2>أعضاء المكتب الولائي</h2>
    <div class="grid" id="wilayaList"></div>

    <h2>رؤساء مكاتب البلديات</h2>
    <div class="grid" id="municipalList"></div>

    <hr>
    <h2>طلب الانخراط في الحزب</h2>
    <form id="membershipForm">
        <input type="text" id="firstName" placeholder="الاسم" required>
        <input type="text" id="lastName" placeholder="اللقب" required>
        <input type="date" id="birthDate" required>
        <input type="tel" id="phone" placeholder="رقم الهاتف" required>
        <button type="submit" class="btn btn-primary">تسجيل الانخراط</button>
    </form>
    <div id="formMessage" style="margin-top: 10px;"></div>

    <div class="member-area">
        <h2>🔒 الفضاء الداخلي (للأعضاء فقط)</h2>
        <div id="memberLoginPanel">
            <div class="member-login">
                <label>كلمة المرور: </label>
                <input type="password" id="memberPassword" placeholder="أدخل كلمة المرور">
                <button id="loginMemberBtn" class="btn btn-primary">دخول</button>
                <div id="loginError" style="color:red; margin-top:5px;"></div>
            </div>
        </div>
        <div id="memberDashboard" class="hidden">
            <div style="display: flex; justify-content: space-between; align-items: center;">
                <h3>لوحة الإدارة</h3>
                <button id="logoutMemberBtn" class="btn btn-outline">تسجيل الخروج</button>
            </div>
            <hr>
            <div>
                <button class="btn btn-outline" onclick="showTab('membersTab')">المنخرطين</button>
                <button class="btn btn-outline" onclick="showTab('wilayaTab')">المكتب الولائي</button>
                <button class="btn btn-outline" onclick="showTab('municipalTab')">رؤساء البلديات</button>
                <button class="btn btn-outline" onclick="showTab('notificationsTab')">التنبيهات</button>
            </div>

            <div id="membersTab" class="tab-content">
                <h3>قائمة المنخرطين</h3>
                <button id="addMemberBtn" class="btn btn-primary" style="margin-bottom:10px;">+ إضافة منخرط</button>
                <div id="membersTableContainer"></div>
            </div>

            <div id="wilayaTab" class="tab-content hidden">
                <h3>إدارة أعضاء المكتب الولائي</h3>
                <button id="addWilayaBtn" class="btn btn-primary">+ إضافة عضو</button>
                <div id="wilayaManageContainer"></div>
            </div>

            <div id="municipalTab" class="tab-content hidden">
                <h3>إدارة رؤساء مكاتب البلديات (12 بلدية)</h3>
                <button id="addMunicipalBtn" class="btn btn-primary">+ إضافة رئيس مكتب بلدية</button>
                <div id="municipalManageContainer"></div>
            </div>

            <div id="notificationsTab" class="tab-content hidden">
                <h3>إصدار تنبيه للأعضاء</h3>
                <input type="text" id="notificationTitle" placeholder="عنوان التنبيه" style="width:100%;">
                <textarea id="notificationMsg" rows="3" placeholder="نص التنبيه"></textarea>
                <button id="sendNotificationBtn" class="btn btn-primary">إرسال التنبيه</button>
                <h4>التنبيهات الحالية</h4>
                <div id="notificationsList"></div>
            </div>
        </div>
    </div>
</div>

<script>
    // ------------------- بيانات أولية افتراضية -------------------
    let wilayaMembers = [
        { id: 1, name: "أحمد بن عيسى", position: "أمين ولاية", email: "ahmed@men.dz", phone: "0555123456" },
        { id: 2, name: "فاطمة الزهراء", position: "نائب الأمين", email: "fatima@men.dz", phone: "0555123457" },
        { id: 3, name: "محمد صالح", position: "أمين المالية", email: "msalah@men.dz", phone: "0555123458" }
    ];
    let municipalReps = [
        { id: 1, commune: "عنابة", name: "علي منصور", phone: "0555123401" },
        { id: 2, commune: "الحجار", name: "سميرة بن سالم", phone: "0555123402" },
        { id: 3, commune: "بوني", name: "رشيد بوعزة", phone: "0555123403" },
        { id: 4, commune: "سرايدي", name: "محمد العربي", phone: "0555123404" },
        { id: 5, commune: "البرحال", name: "نادية حماني", phone: "0555123405" },
        { id: 6, commune: "وادي العنبر", name: "كريم بن سالم", phone: "0555123406" },
        { id: 7, commune: "تريعات", name: "ليلى بومدين", phone: "0555123407" },
        { id: 8, commune: "الشفافية", name: "عبد الله مرزوق", phone: "0555123408" },
        { id: 9, commune: "الزيتونة", name: "فوزية خالد", phone: "0555123409" },
        { id: 10, commune: "المنظر", name: "يوسف بن يحيى", phone: "0555123410" },
        { id: 11, commune: "العلمة", name: "سعيد بوعافية", phone: "0555123411" },
        { id: 12, commune: "الحامة", name: "نور الهدى بن عيسى", phone: "0555123412" }
    ];
    let members = [];
    let notifications = [];

    function loadData() {
        let storedWilaya = localStorage.getItem("men_wilaya");
        if (storedWilaya) wilayaMembers = JSON.parse(storedWilaya);
        let storedMunicipal = localStorage.getItem("men_municipal");
        if (storedMunicipal) municipalReps = JSON.parse(storedMunicipal);
        let storedMembers = localStorage.getItem("men_members");
        if (storedMembers) members = JSON.parse(storedMembers);
        else {
            members = [
                { id: 1, firstName: "محمد", lastName: "علي", birthDate: "1980-01-01", phone: "0777123456", membershipNumber: "MEN-1001", membershipDate: "2024-01-15", status: "approved" },
                { id: 2, firstName: "ليلى", lastName: "حسن", birthDate: "1985-05-10", phone: "0777123457", membershipNumber: "MEN-1002", membershipDate: "2024-02-20", status: "approved" }
            ];
            saveMembers();
        }
        let storedNotif = localStorage.getItem("men_notifications");
        if (storedNotif) notifications = JSON.parse(storedNotif);
        else {
            notifications = [{ id: 1, title: "اجتماع", message: "اجتماع المكتب الولائي يوم السبت القادم", date: new Date().toLocaleString() }];
            saveNotifications();
        }
    }

    function saveWilaya() { localStorage.setItem("men_wilaya", JSON.stringify(wilayaMembers)); }
    function saveMunicipal() { localStorage.setItem("men_municipal", JSON.stringify(municipalReps)); }
    function saveMembers() { localStorage.setItem("men_members", JSON.stringify(members)); }
    function saveNotifications() { localStorage.setItem("men_notifications", JSON.stringify(notifications)); }

    function renderPublic() {
        let wilayaHtml = '';
        wilayaMembers.forEach(m => {
            wilayaHtml += `
                <div class="card">
                    <strong>${m.name}</strong><br>
                    ${m.position}<br>
                    ${m.email ? m.email : ''} ${m.phone ? m.phone : ''}
                    ${m.position === 'أمين ولاية' ? '<div class="badge">الأمين الولائي الحالي</div>' : ''}
                </div>
            `;
        });
        document.getElementById('wilayaList').innerHTML = wilayaHtml;

        let municipalHtml = '';
        municipalReps.forEach(m => {
            municipalHtml += `
                <div class="card">
                    <strong>${m.commune}</strong><br>
                    ${m.name}<br>
                    ${m.phone || ''}
                </div>
            `;
        });
        document.getElementById('municipalList').innerHTML = municipalHtml;
    }

    document.getElementById('membershipForm').addEventListener('submit', function(e) {
        e.preventDefault();
        let firstName = document.getElementById('firstName').value.trim();
        let lastName = document.getElementById('lastName').value.trim();
        let birthDate = document.getElementById('birthDate').value;
        let phone = document.getElementById('phone').value.trim();

        if (!firstName || !lastName || !birthDate || !phone) {
            document.getElementById('formMessage').innerHTML = '<span style="color:red;">الرجاء ملء جميع الحقول</span>';
            return;
        }
        if (members.find(m => m.phone === phone)) {
            document.getElementById('formMessage').innerHTML = '<span style="color:red;">رقم الهاتف مسجل مسبقاً</span>';
            return;
        }
        let newId = members.length ? Math.max(...members.map(m => m.id)) + 1 : 1;
        let membershipNumber = `MEN-${1000 + newId}`;
        let newMember = {
            id: newId,
            firstName, lastName, birthDate, phone,
            membershipNumber, membershipDate: new Date().toISOString().split('T')[0],
            status: 'pending'
        };
        members.push(newMember);
        saveMembers();
        document.getElementById('formMessage').innerHTML = '<span style="color:green;">تم إرسال طلب الانخراط، سيتم التواصل معك قريباً</span>';
        this.reset();
        if (document.getElementById('memberDashboard') && !document.getElementById('memberDashboard').classList.contains('hidden')) {
            renderMembersTable();
        }
    });

    let currentMemberTab = 'membersTab';

    function showTab(tabId) {
        document.querySelectorAll('.tab-content').forEach(t => t.classList.add('hidden'));
        document.getElementById(tabId).classList.remove('hidden');
        currentMemberTab = tabId;
        if (tabId === 'membersTab') renderMembersTable();
        if (tabId === 'wilayaTab') renderWilayaManage();
        if (tabId === 'municipalTab') renderMunicipalManage();
        if (tabId === 'notificationsTab') renderNotificationsList();
    }

    function renderMembersTable() {
        let html = '<table><th>الاسم</th><th>رقم الانخراط</th><th>تاريخ الميلاد</th><th>الهاتف</th><th>تاريخ الانخراط</th><th>الحالة</th><th>إجراءات</th> </tr>';
        members.forEach(m => {
            html += `<tr>
                <td>${m.firstName} ${m.lastName}</td>
                <td>${m.membershipNumber}</td>
                <td>${m.birthDate}</td>
                <td>${m.phone}</td>
                <td>${m.membershipDate}</td>
                <td>${m.status === 'approved' ? 'مقبول' : 'قيد الانتظار'}</td>
                <td>
                    <button class="action-btn edit-btn" onclick="editMember(${m.id})">تعديل</button>
                    <button class="action-btn delete-btn" onclick="deleteMember(${m.id})">حذف</button>
                    ${m.status !== 'approved' ? `<button class="action-btn" onclick="approveMember(${m.id})">قبول</button>` : ''}
                </td>
            </tr>`;
        });
        html += '</table>';
        document.getElementById('membersTableContainer').innerHTML = html;
    }

    window.editMember = function(id) {
        let member = members.find(m => m.id === id);
        let newFirstName = prompt("الاسم", member.firstName);
        if (newFirstName) member.firstName = newFirstName;
        let newLastName = prompt("اللقب", member.lastName);
        if (newLastName) member.lastName = newLastName;
        let newPhone = prompt("رقم الهاتف", member.phone);
        if (newPhone) member.phone = newPhone;
        saveMembers();
        renderMembersTable();
    };

    window.deleteMember = function(id) {
        if (confirm("هل أنت متأكد من حذف هذا المنخرط؟")) {
            members = members.filter(m => m.id !== id);
            saveMembers();
            renderMembersTable();
        }
    };

    window.approveMember = function(id) {
        let member = members.find(m => m.id === id);
        if (member) {
            member.status = 'approved';
            saveMembers();
            renderMembersTable();
        }
    };

    document.getElementById('addMemberBtn')?.addEventListener('click', () => {
        let firstName = prompt("الاسم");
        let lastName = prompt("اللقب");
        let birthDate = prompt("تاريخ الميلاد (YYYY-MM-DD)");
        let phone = prompt("رقم الهاتف");
        if (firstName && lastName && birthDate && phone) {
            let newId = members.length ? Math.max(...members.map(m => m.id)) + 1 : 1;
            let membershipNumber = `MEN-${1000 + newId}`;
            members.push({
                id: newId, firstName, lastName, birthDate, phone,
                membershipNumber, membershipDate: new Date().toISOString().split('T')[0],
                status: 'approved'
            });
            saveMembers();
            renderMembersTable();
        }
    });

    function renderWilayaManage() {
        let html = '<table><tr><th>الاسم</th><th>المنصب</th><th>البريد الإلكتروني</th><th>الهاتف</th><th>إجراءات</th></tr>';
        wilayaMembers.forEach(w => {
            html += `<tr>
                <td>${w.name}</td>
                <td>${w.position}</td>
                <td>${w.email || ''}</td>
                <td>${w.phone || ''}</td>
                <td>
                    <button class="action-btn edit-btn" onclick="editWilaya(${w.id})">تعديل</button>
                    <button class="action-btn delete-btn" onclick="deleteWilaya(${w.id})">حذف</button>
                </td>
            </tr>`;
        });
        html += '</table>';
        document.getElementById('wilayaManageContainer').innerHTML = html;
    }
    window.editWilaya = function(id) {
        let w = wilayaMembers.find(x => x.id === id);
        let newName = prompt("الاسم", w.name);
        if (newName) w.name = newName;
        let newPos = prompt("المنصب", w.position);
        if (newPos) w.position = newPos;
        let newEmail = prompt("البريد الإلكتروني", w.email);
        if (newEmail !== null) w.email = newEmail;
        let newPhone = prompt("الهاتف", w.phone);
        if (newPhone !== null) w.phone = newPhone;
        saveWilaya();
        renderWilayaManage();
        renderPublic();
    };
    window.deleteWilaya = function(id) {
        if (confirm("حذف العضو؟")) {
            wilayaMembers = wilayaMembers.filter(x => x.id !== id);
            saveWilaya();
            renderWilayaManage();
            renderPublic();
        }
    };
    document.getElementById('addWilayaBtn')?.addEventListener('click', () => {
        let name = prompt("الاسم");
        let position = prompt("المنصب");
        if (name && position) {
            let newId = wilayaMembers.length ? Math.max(...wilayaMembers.map(x => x.id)) + 1 : 1;
            wilayaMembers.push({ id: newId, name, position, email: '', phone: '' });
            saveWilaya();
            renderWilayaManage(
