<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>بەڕێوەبردنی قوتابیان و کامێرا</title>
    <style>
        :root { --blue: #3498db; --green: #27ae60; --red: #e74c3c; --orange: #f39c12; --dark: #2c3e50; }
        body { font-family: 'Segoe UI', Tahoma, sans-serif; background: #f0f2f5; margin: 0; padding: 20px; direction: rtl; }
        .main-grid { display: grid; grid-template-columns: 400px 1fr; gap: 20px; max-width: 1300px; margin: auto; }
        .card { background: white; padding: 20px; border-radius: 12px; box-shadow: 0 5px 15px rgba(0,0,0,0.1); }
        
        /* شێوازی فۆرم و دوگمەکان */
        input { width: 100%; padding: 10px; margin: 8px 0; border: 1px solid #ddd; border-radius: 6px; box-sizing: border-box; }
        .button-group { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; margin-top: 15px; }
        .btn { border: none; padding: 12px; border-radius: 6px; cursor: pointer; color: white; font-weight: bold; transition: 0.3s; }
        .btn-save { background: var(--green); grid-column: span 2; }
        .btn-update { background: var(--orange); }
        .btn-delete { background: var(--red); }
        .btn-connect { background: var(--dark); margin-bottom: 10px; width: 100%; }

        /* بەشی کامێرا */
        #camera-container { width: 100%; background: #000; border-radius: 8px; overflow: hidden; margin-bottom: 10px; position: relative; }
        video { width: 100%; display: block; }
        canvas { display: none; }
        .snap-btn { position: absolute; bottom: 10px; left: 50%; transform: translateX(-50%); background: rgba(255,255,255,0.3); border: 2px solid white; width: 50px; height: 50px; border-radius: 50%; cursor: pointer; }

        /* خشتەی قوتابیان */
        table { width: 100%; border-collapse: collapse; margin-top: 10px; }
        th, td { padding: 10px; border-bottom: 1px solid #eee; text-align: right; }
        .img-table { width: 40px; height: 40px; border-radius: 50%; object-fit: cover; }
    </style>
</head>
<body>

    <div class="main-grid">
        <div class="card">
            <button id="connectBtn" class="btn btn-connect">🔌 پەیوەستکردنی ڕادار (Arduino)</button>
            
            <div id="camera-container">
                <video id="video" autoplay></video>
                <button class="snap-btn" onclick="takeSnapshot()" title="گرتنی وێنە"></button>
            </div>
            <canvas id="canvas"></canvas>

            <h3 id="formTitle">تۆمارکردنی نوێ</h3>
            <input type="text" id="stuName" placeholder="ناوی تەواو">
            <input type="text" id="stuClass" placeholder="پۆل">
            <input type="text" id="stuCard" placeholder="ID کارت (خۆکار لۆد دەبێت)" readonly>
            <input type="text" id="stuPhoto" placeholder="ناوی وێنە (نموونە: student1.jpg)">

            <div class="button-group">
                <button class="btn btn-save" onclick="saveData()">💾 خەزنکردن</button>
                <button class="btn btn-update" onclick="updateData()">🔄 نوێکردنەوە</button>
                <button class="btn btn-delete" onclick="deleteData()">🗑️ سڕینەوە</button>
            </div>
        </div>

        <div class="card">
            <h2>📋 لیستی قوتابیان</h2>
            <table id="studentTable">
                <thead>
                    <tr>
                        <th>وێنە</th>
                        <th>ناو</th>
                        <th>پۆل</th>
                        <th>ID کارت</th>
                    </tr>
                </thead>
                <tbody></tbody>
            </table>
        </div>
    </div>

<script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-app.js";
    import { getFirestore, collection, addDoc, getDocs, updateDoc, deleteDoc, doc, query, where, onSnapshot } from "https://www.gstatic.com/firebasejs/10.7.1/firebase-firestore.js";

    const firebaseConfig = {
        apiKey: "AIzaSyCNE5SrgyfTV6_6fieRCLaKPyAGk0ox-FM",
        authDomain: "school-system-4d4da.firebaseapp.com",
        projectId: "school-system-4d4da",
        storageBucket: "school-system-4d4da.firebasestorage.app",
        messagingSenderId: "554610137178",
        appId: "1:554610137178:web:4b549d67471722030da063"
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    let selectedDocId = null;

    // --- ١. بەستنەوەی کامێرا ---
    const video = document.getElementById('video');
    navigator.mediaDevices.getUserMedia({ video: true }).then(stream => { video.srcObject = stream; });

    window.takeSnapshot = function() {
        const canvas = document.getElementById('canvas');
        const context = canvas.getContext('2d');
        canvas.width = video.videoWidth;
        canvas.height = video.videoHeight;
        context.drawImage(video, 0, 0);
        
        // دابەزاندنی وێنەکە بۆ ئەوەی بیخەیتە فۆڵدەری images
        const link = document.createElement('a');
        link.download = document.getElementById('stuName').value + '.jpg' || 'student.jpg';
        link.href = canvas.toDataURL('image/jpeg');
        link.click();
        document.getElementById('stuPhoto').value = link.download;
    };

    // --- ٢. پەیوەستکردنی ئاردوینۆ ---
    document.getElementById('connectBtn').onclick = async () => {
        const port = await navigator.serial.requestPort();
        await port.open({ baudRate: 9600 });
        const reader = port.readable.getReader();
        while (true) {
            const { value, done } = await reader.read();
            if (done) break;
            const cardID = new TextDecoder().decode(value).trim().toLowerCase();
            document.getElementById('stuCard').value = cardID;
            checkExistingStudent(cardID);
        }
    };

    // --- ٣. پشکنینی قوتابی ئەگەر هەبێت ---
    async function checkExistingStudent(cardID) {
        const q = query(collection(db, "students"), where("cardID", "==", cardID));
        const snap = await getDocs(q);
        if (!snap.empty) {
            const data = snap.docs[0].data();
            selectedDocId = snap.docs[0].id;
            document.getElementById('stuName').value = data.name;
            document.getElementById('stuClass').value = data.class;
            document.getElementById('stuPhoto').value = data.photoName;
            document.getElementById('formTitle').innerText = "دەستکاری قوتابی";
        } else {
            selectedDocId = null;
            document.getElementById('stuName').value = "";
            document.getElementById('stuClass').value = "";
            document.getElementById('stuPhoto').value = "";
            document.getElementById('formTitle').innerText = "تۆمارکردنی قوتابی تازە";
        }
    }

    // --- ٤. فەنکشنەکانی CRUD (Save, Update, Delete) ---
    window.saveData = async () => {
        const data = {
            name: document.getElementById('stuName').value,
            class: document.getElementById('stuClass').value,
            cardID: document.getElementById('stuCard').value,
            photoName: document.getElementById('stuPhoto').value
        };
        await addDoc(collection(db, "students"), data);
        alert("خەزن کرا!");
    };

    window.updateData = async () => {
        if (!selectedDocId) return alert("سەرەتا کارتەکە سکان بکە");
        const docRef = doc(db, "students", selectedDocId);
        await updateDoc(docRef, {
            name: document.getElementById('stuName').value,
            class: document.getElementById('stuClass').value,
            photoName: document.getElementById('stuPhoto').value
        });
        alert("نوێکرایەوە!");
    };

    window.deleteData = async () => {
        if (!selectedDocId || !confirm("دڵنیای لە سڕینەوە؟")) return;
        await deleteDoc(doc(db, "students", selectedDocId));
        alert("سڕایەوە!");
        location.reload();
    };

    // --- ٥. پیشاندانی لیستەکە بە ڵایڤ ---
    onSnapshot(collection(db, "students"), (snap) => {
        const tbody = document.querySelector("#studentTable tbody");
        tbody.innerHTML = "";
        snap.forEach(doc => {
            const s = doc.data();
            tbody.innerHTML += `<tr>
                <td><img src="images/${s.photoName}" class="img-table" onerror="this.src='images/default.jpg'"></td>
                <td>${s.name}</td>
                <td>${s.class}</td>
                <td>${s.cardID}</td>
            </tr>`;
        });
    });
</script>
</body>
</html>
