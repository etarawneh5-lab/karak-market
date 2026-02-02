[index.html](https://github.com/user-attachments/files/25025459/index.html)
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>سوق الكرك المطور v2.0</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #002b5c; --secondary: #ff9900; --bg: #f0f2f5;
            --text: #333; --card-bg: #ffffff;
        }
        [data-theme="dark"] {
            --primary: #0a192f; --secondary: #ff9900; --bg: #020c1b;
            --text: #e6f1ff; --card-bg: #112240;
        }
        body { font-family: 'Segoe UI', Tahoma, sans-serif; background: var(--bg); color: var(--text); margin: 0; transition: 0.3s; }
        
        .page { display: none; min-height: 100vh; animation: fadeIn 0.4s; }
        .page.active { display: block; }
        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        /* شاشة الدخول */
        #login-page { background: linear-gradient(45deg, var(--primary), #112240); display: none; align-items: center; justify-content: center; position: fixed; inset: 0; z-index: 9999; }
        #login-page.active { display: flex; }
        .login-card { background: var(--card-bg); padding: 30px; border-radius: 20px; width: 90%; max-width: 380px; text-align: center; }

        /* الهيدر والوضع الليلي */
        header { background: var(--primary); color: white; padding: 15px; display: flex; justify-content: space-between; align-items: center; position: sticky; top: 0; z-index: 100; }
        .theme-toggle { background: none; border: 1px solid rgba(255,255,255,0.3); color: white; padding: 5px 10px; border-radius: 20px; cursor: pointer; }

        /* الإعلانات */
        .grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(160px, 1fr)); gap: 12px; padding: 12px; }
        .card { background: var(--card-bg); border-radius: 12px; overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,0.1); position: relative; cursor: pointer; }
        .card img { width: 100%; height: 130px; object-fit: cover; }
        .status-badge { position: absolute; top: 5px; left: 5px; background: #28a745; color: white; padding: 2px 6px; border-radius: 4px; font-size: 10px; }
        .status-sold { background: #dc3545; }

        /* تفاصيل الإعلان */
        .details-container { padding: 20px; background: var(--card-bg); border-radius: 20px 20px 0 0; margin-top: -20px; position: relative; }
        .img-slider { display: flex; overflow-x: auto; scroll-snap-type: x mandatory; height: 250px; background: #000; }
        .img-slider img { flex: 0 0 100%; object-fit: contain; scroll-snap-align: start; }
        .price-big { font-size: 1.8rem; color: var(--secondary); font-weight: bold; margin: 10px 0; }

        /* أزرار الإجراءات */
        .action-bar { position: fixed; bottom: 0; width: 100%; background: var(--card-bg); padding: 15px; display: flex; gap: 10px; box-shadow: 0 -2px 10px rgba(0,0,0,0.1); box-sizing: border-box; }
        .btn { flex: 1; padding: 12px; border-radius: 10px; border: none; font-weight: bold; cursor: pointer; text-align: center; text-decoration: none; display: flex; align-items: center; justify-content: center; gap: 5px; }
        .btn-call { background: var(--primary); color: white; }
        .btn-wa { background: #25d366; color: white; }
        .btn-share { background: #eee; color: #333; }

        .add-fab { position: fixed; bottom: 90px; left: 20px; width: 55px; height: 55px; background: var(--secondary); color: white; border-radius: 50%; display: none; align-items: center; justify-content: center; box-shadow: 0 4px 15px rgba(0,0,0,0.3); border: none; cursor: pointer; z-index: 500; }
        body.is-admin .add-fab { display: flex; }

        .input-box { width: 100%; padding: 12px; margin-bottom: 10px; border: 1px solid #ddd; border-radius: 8px; background: var(--card-bg); color: var(--text); box-sizing: border-box; }
        .modal { position: fixed; inset: 0; background: rgba(0,0,0,0.8); display: none; align-items: center; justify-content: center; z-index: 2000; }
        .modal-content { background: var(--card-bg); width: 95%; max-width: 450px; padding: 20px; border-radius: 15px; max-height: 85vh; overflow-y: auto; }
    </style>
</head>
<body id="main-body" data-theme="light">

    <div id="login-page" class="page active">
        <div class="login-card">
            <h2 style="color: var(--secondary)">سوق الكرك v2</h2>
            <input type="text" id="login-u" class="input-box" placeholder="اسم المستخدم">
            <input type="password" id="login-p" class="input-box" placeholder="كلمة السر (للأدمن فقط)">
            <button class="btn btn-call" style="width: 100%" onclick="handleLogin()">دخول</button>
            <p style="font-size: 0.8rem; margin-top: 10px; opacity: 0.7">للدخول كزائر اكتب أي اسم واترك كلمة السر فارغة</p>
        </div>
    </div>

    <div id="market-page" class="page">
        <header>
            <div style="display: flex; gap: 10px; align-items: center;">
                <button class="theme-toggle" onclick="toggleTheme()"><i class="fas fa-moon"></i></button>
                <span id="user-name-display"></span>
            </div>
            <strong>سوق الكرك</strong>
            <button onclick="location.reload()" style="background:none; border:none; color:white;"><i class="fas fa-sign-out-alt"></i></button>
        </header>

        <div style="padding: 15px;">
            <input type="text" id="searchBar" class="input-box" oninput="renderAds()" placeholder="ابحث في الكرك...">
            <div id="ads-grid" class="grid"></div>
        </div>

        <button class="add-fab" onclick="showModal(true)"><i class="fas fa-plus"></i></button>
    </div>

    <div id="details-page" class="page">
        <div class="img-slider" id="d-slider"></div>
        <button onclick="showPage('market-page')" style="position:absolute; top:20px; right:20px; background:rgba(0,0,0,0.5); color:white; border:none; width:40px; height:40px; border-radius:50%;"><i class="fas fa-arrow-right"></i></button>
        
        <div class="details-container">
            <div id="d-status"></div>
            <div class="price-big" id="d-price"></div>
            <h2 id="d-title" style="margin:0 0 10px 0"></h2>
            <div style="color:#888; margin-bottom:15px;"><i class="fas fa-map-marker-alt"></i> <span id="d-loc"></span></div>
            <p id="d-desc" style="line-height:1.6; white-space: pre-wrap;"></p>
            <div style="height: 100px;"></div> </div>

        <div class="action-bar">
            <a id="call-btn" href="#" class="btn btn-call"><i class="fas fa-phone"></i> اتصال</a>
            <a id="wa-btn" href="#" target="_blank" class="btn btn-wa"><i class="fab fa-whatsapp"></i> واتساب</a>
            <button onclick="shareAd()" class="btn btn-share"><i class="fas fa-share-alt"></i></button>
        </div>
    </div>

    <div id="ad-modal" class="modal">
        <div class="modal-content">
            <h3>إضافة إعلان جديد</h3>
            <input type="text" id="in-title" class="input-box" placeholder="عنوان الإعلان">
            <input type="number" id="in-price" class="input-box" placeholder="السعر بالدينار">
            <select id="in-loc" class="input-box">
                <option value="المرج">المرج</option><option value="الثنية">الثنية</option><option value="مؤتة">مؤتة</option><option value="المزار">المزار</option>
            </select>
            <textarea id="in-desc" class="input-box" placeholder="اكتب تفاصيل الإعلان..." style="height:100px"></textarea>
            <p style="font-size: 0.8rem; margin: 0 0 5px 0;">اختر صورة واحدة أو أكثر:</p>
            <input type="file" id="in-imgs" class="input-box" accept="image/*" multiple>
            <label><input type="checkbox" id="in-feat"> إعلان مميز ⭐</label>
            <button class="btn btn-call" style="width:100%; margin-top:15px;" onclick="saveAd()">نشر الإعلان</button>
            <button class="btn btn-share" style="width:100%; margin-top:10px;" onclick="showModal(false)">إلغاء</button>
        </div>
    </div>

    <script>
        let ads = JSON.parse(localStorage.getItem('karak_v2_db')) || [];
        const adminPhone = "0798488307";
        let currentAd = null;

        // نظام الدخول
        function handleLogin() {
            const u = document.getElementById('login-u').value;
            const p = document.getElementById('login-p').value;
            if(!u) return alert("يرجى كتابة اسمك");

            if(u === 'moh' && p === '1998') {
                document.body.classList.add('is-admin');
                document.getElementById('user-name-display').innerText = "المدير";
            } else {
                document.getElementById('user-name-display').innerText = u;
            }
            showPage('market-page');
            renderAds();
        }

        // تبديل الصفحات
        function showPage(pageId) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(pageId).classList.add('active');
            window.scrollTo(0,0);
        }

        // الوضع الليلي
        function toggleTheme() {
            const body = document.body;
            const isDark = body.getAttribute('data-theme') === 'dark';
            body.setAttribute('data-theme', isDark ? 'light' : 'dark');
            document.querySelector('.theme-toggle i').className = isDark ? 'fas fa-moon' : 'fas fa-sun';
        }

        // عرض الإعلانات
        function renderAds() {
            const grid = document.getElementById('ads-grid');
            const search = document.getElementById('searchBar').value.toLowerCase();
            grid.innerHTML = '';

            let filtered = ads.filter(a => a.title.toLowerCase().includes(search));
            filtered.sort((a,b) => b.feat - a.feat);

            filtered.forEach(ad => {
                const card = document.createElement('div');
                card.className = 'card';
                card.innerHTML = `
                    <div class="status-badge ${ad.sold ? 'status-sold' : ''}">${ad.sold ? 'تم البيع' : 'متوفر'}</div>
                    <img src="${ad.images[0]}" onclick="openDetails(${ad.id})">
                    <div style="padding:10px;" onclick="openDetails(${ad.id})">
                        <div style="color:var(--secondary); font-weight:bold">${ad.price} د.أ</div>
                        <div style="font-size:0.9rem; margin:5px 0">${ad.title}</div>
                        ${document.body.classList.contains('is-admin') ? 
                        `<button onclick="toggleSold(${ad.id}, event)" style="font-size:0.7rem; color:blue; border:none; background:none; padding:0">تغيير الحالة</button> | 
                         <button onclick="deleteAd(${ad.id}, event)" style="font-size:0.7rem; color:red; border:none; background:none; padding:0">حذف</button>` : ''}
                    </div>
                `;
                grid.appendChild(card);
            });
        }

        // فتح التفاصيل
        function openDetails(id) {
            currentAd = ads.find(a => a.id === id);
            const slider = document.getElementById('d-slider');
            slider.innerHTML = currentAd.images.map(img => `<img src="${img}">`).join('');
            
            document.getElementById('d-title').innerText = currentAd.title;
            document.getElementById('d-price').innerText = currentAd.price + " دينار أردني";
            document.getElementById('d-loc').innerText = currentAd.loc;
            document.getElementById('d-desc').innerText = currentAd.desc;
            document.getElementById('d-status').innerHTML = currentAd.sold ? 
                '<span style="color:red; font-weight:bold">هذا الإعلان تم بيعه</span>' : 
                '<span style="color:green; font-weight:bold">متوفر حالياً</span>';

            document.getElementById('call-btn').href = "tel:" + adminPhone;
            document.getElementById('wa-btn').href = `https://wa.me/962${adminPhone.substring(1)}?text=بخصوص إعلان: ${currentAd.title}`;
            
            showPage('details-page');
        }

        // حفظ إعلان جديد (صور متعددة)
        async function saveAd() {
            const title = document.getElementById('in-title').value;
            const price = document.getElementById('in-price').value;
            const files = document.getElementById('in-imgs').files;

            if(!title || !price || files.length === 0) return alert("يرجى إكمال البيانات والصور");

            const images = [];
            for(let file of files) {
                const base64 = await toBase64(file);
                images.push(base64);
            }

            const newAd = {
                id: Date.now(),
                title, price,
                loc: document.getElementById('in-loc').value,
                desc: document.getElementById('in-desc').value,
                feat: document.getElementById('in-feat').checked,
                images,
                sold: false
            };

            ads.push(newAd);
            localStorage.setItem('karak_v2_db', JSON.stringify(ads));
            showModal(false);
            renderAds();
        }

        const toBase64 = file => new Promise((resolve, reject) => {
            const reader = new FileReader();
            reader.readAsDataURL(file);
            reader.onload = () => resolve(reader.result);
            reader.onerror = error => reject(error);
        });

        // وظائف إضافية
        function toggleSold(id, e) {
            e.stopPropagation();
            const ad = ads.find(a => a.id === id);
            ad.sold = !ad.sold;
            localStorage.setItem('karak_v2_db', JSON.stringify(ads));
            renderAds();
        }

        function deleteAd(id, e) {
            e.stopPropagation();
            if(confirm("حذف؟")) {
                ads = ads.filter(a => a.id !== id);
                localStorage.setItem('karak_v2_db', JSON.stringify(ads));
                renderAds();
            }
        }

        function shareAd() {
            if (navigator.share) {
                navigator.share({
                    title: currentAd.title,
                    text: `شاهد هذا الإعلان في سوق الكرك: ${currentAd.title} بسعر ${currentAd.price} دينار`,
                    url: window.location.href
                });
            } else { alert("خاصية المشاركة غير مدعومة في متصفحك"); }
        }

        function showModal(show) { document.getElementById('ad-modal').style.display = show ? 'flex' : 'none'; }
    </script>
</body>
</html>
