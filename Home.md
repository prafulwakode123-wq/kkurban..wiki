Welcome to the kkurban. wiki!
<!doctype html>

<html lang="mr">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>K.K URBAN Co-operative - सभासद फॉर्म</title>
  <style>
    :root{--accent:#1565c0;--bg:#f7f9fc}
    html,body{height:100%;margin:0;font-family:system-ui,-apple-system,Segoe UI,Roboto,'Noto Sans',sans-serif;background:var(--bg);color:#111}
    .wrap{max-width:480px;margin:18px auto;padding:16px}
    .card{background:#fff;border-radius:12px;box-shadow:0 6px 22px rgba(16,24,40,0.06);padding:16px}
    h1{font-size:20px;margin:0 0 8px}
    p.sub{color:#555;margin:0 0 12px;font-size:14px}
    label{display:block;font-size:13px;margin:10px 0 6px}
    input,select,button,textarea{width:100%;padding:10px 12px;border-radius:8px;border:1px solid #e6eef8;font-size:15px;box-sizing:border-box}
    .row{display:flex;gap:8px}
    .small{width:30%}
    .muted{font-size:13px;color:#666}
    .success{background:#e6f7ec;border:1px solid #b7e7c6;color:#1e7a3a;padding:10px;border-radius:8px}
    .btn{background:var(--accent);color:#fff;border:none;margin-top:10px}
    .ghost{background:#fff;border:1px solid #cfe6ff;color:var(--accent)}
    .wa{background:#25d366;color:#fff}
    .note{font-size:13px;color:#444;margin-top:8px}
  </style>
</head>
<body>
  <div class="wrap">
    <div class="card">
      <h1>K.K URBAN Co-operative Credit Society</h1>
      <p class="sub">सभासद बनण्यासाठी फॉर्म — मोबाईल फ्रेंडली</p><form id="memberForm" autocomplete="off">
    <label>मोबाईल नंबर</label>
    <input id="mobile" type="tel" placeholder="उदा. 91XXXXXXXXXX" required />

    <label>Aadhaar नंबर</label>
    <input id="aadhaar" type="text" inputmode="numeric" maxlength="12" placeholder="१२ अंका Aadhaar" />

    <div class="row" style="margin-top:6px;">
      <input id="otp" type="text" maxlength="6" placeholder="OTP" />
      <button type="button" id="sendOtp" class="ghost">OTP पाठवा</button>
    </div>

    <label>नाव</label>
    <input id="name" type="text" placeholder="आपले पूर्ण नाव" />

    <label>जन्मतारीख</label>
    <input id="dob" type="date" />

    <label>पत्ता</label>
    <textarea id="address" rows="2" placeholder="पत्ता"></textarea>

    <label>नोंदी / टिप्पणी (ऐच्छिक)</label>
    <textarea id="notes" rows="2" placeholder="नोट्स"></textarea>

    <button id="saveBtn" class="btn" type="button">सभासद म्हणून नोंद करा</button>
  </form>

  <div id="result" style="margin-top:12px;display:none" class="success"></div>

  <div style="margin-top:12px">
    <button id="waBtn" class="wa" style="display:none">WhatsApp वर सदस्याला संदेश पाठवा</button>
  </div>

  <p class="note">टीप: ही डेमो पेज आहे. Aadhaar ची खरे पडताळणी करण्यासाठी तुम्हाला सरकारी/प्रमाणित प्रदात्यांचे API आणि बॅकएंड लागू करावे लागेल. खाली Deployment नोट्स वाचा.</p>

  <div style="margin-top:12px;background:#fff8e6;border-radius:8px;padding:10px;border:1px solid #ffe9b3">
    <strong>Deployment नोट्स (महत्त्वाचे)</strong>
    <ul style="padding-left:18px;margin:8px 0 0;color:#333">
      <li>प्रोडक्शनसाठी <em>UIDAI / eKYC</em> किंवा प्रमाणित third-party provider कडे बॅकएंड रीक्वेस्ट करावी लागेल.</li>
      <li>Aadhaar OTP flow फक्त backend वरून हाताळा — फ्रंटएंडवर संवेदनशील प्रोसेस ठेवू नये.</li>
      <li>WhatsApp ऑटोमेसेजसाठी WhatsApp Business API किंवा Twilio/360dialog सारखी सेवा लागते.</li>
      <li>डेटा सुरक्षित ठेवण्यासाठी HTTPS आणि योग्य प्रमाणिकरण आवश्यक आहे.</li>
    </ul>
  </div>

</div>

  </div>  <script>
    // ----- MOCK demo logic -----
    const sendOtpBtn = document.getElementById('sendOtp');
    const aadhaarInput = document.getElementById('aadhaar');
    const otpInput = document.getElementById('otp');
    const nameInput = document.getElementById('name');
    const dobInput = document.getElementById('dob');
    const addressInput = document.getElementById('address');
    const saveBtn = document.getElementById('saveBtn');
    const resultDiv = document.getElementById('result');
    const waBtn = document.getElementById('waBtn');
    const mobileInput = document.getElementById('mobile');

    // For demo: if Aadhaar matches this sample, auto-fill will happen after OTP verify
    const MOCK_DB = {
      '111122223333': {name:'प्रफुल शर्मा', dob:'1990-05-10', address:'रजोतपूरा, अकोला'}
    };

    let serverOtp = null;
    sendOtpBtn.addEventListener('click', ()=>{
      const aad = aadhaarInput.value.trim();
      if(!/^[0-9]{12}$/.test(aad)){
        alert('कृपया वैध 12 अंकी Aadhaar द्या (डेमो).');
        return;
      }
      // DEMO: simulate server generating OTP and sending to user's mobile
      serverOtp = '123456';
      sendOtpBtn.textContent = 'OTP पाठवले (डेमो)';
      sendOtpBtn.disabled = true;
      setTimeout(()=>{ sendOtpBtn.disabled = false; sendOtpBtn.textContent='OTP पाठवा'; }, 10000);
      alert('डेमो OTP = 123456 (हा सर्व्हर-सिम्युलेटेड आहे).')
    });

    otpInput.addEventListener('input', ()=>{
      if(otpInput.value.length===6){
        if(otpInput.value === serverOtp){
          // If Aadhaar exists in MOCK_DB auto-fill fields
          const aad = aadhaarInput.value.trim();
          if(MOCK_DB[aad]){
            const person = MOCK_DB[aad];
            nameInput.value = person.name;
            dobInput.value = person.dob;
            addressInput.value = person.address;
            resultDiv.style.display='block';
            resultDiv.textContent='OTP पडताळणी यशस्वी — माहिती auto-fill झाली.';
            waBtn.style.display='inline-block';
          } else {
            resultDiv.style.display='block';
            resultDiv.textContent='OTP पडताळणी यशस्वी — परंतु Aadhaar वरून माहिती सापडली नाही. कृपया माहिती भरा.';
            waBtn.style.display='inline-block';
          }
        } else {
          alert('OTP बरोबर नाही. डेमो OTP = 123456 तपासा.');
        }
      }
    });

    saveBtn.addEventListener('click', ()=>{
      const data = {
        mobile: mobileInput.value.trim(),
        aadhaar: aadhaarInput.value.trim(),
        name: nameInput.value.trim(),
        dob: dobInput.value,
        address: addressInput.value.trim(),
        notes: document.getElementById('notes').value.trim()
      };
      // For demo, just show success message. In real app, POST to server endpoint to save.
      if(!data.mobile){ alert('मोबाईल नंबर द्या'); return; }
      resultDiv.style.display='block';
      resultDiv.textContent = 'सभासद नोंदणीकृत (डेमो). नावे: ' + (data.name||'—');
      waBtn.style.display='inline-block';
      // Store temporarily to localStorage (demo)
      localStorage.setItem('lastMember', JSON.stringify(data));
    });

    waBtn.addEventListener('click', ()=>{
      // Prepare a Marathi WhatsApp message and open wa.me link
      const stored = JSON.parse(localStorage.getItem('lastMember')||'{}');
      const name = stored.name || nameInput.value || 'नाव';
      const mobile = stored.mobile || mobileInput.value || '';
      const msg = नमस्कार ${name}%0Aआपण K.K URBAN Co-operative चे सभासद म्हणून यशस्वीरित्या नोंद झाला आहात.%0Aआम्ही आपले स्वागत करतो.;
      // Use wa.me link (opens WhatsApp chat). Note: automatic sending requires WhatsApp Business API.
      const waLink = 'https://wa.me/' + (mobile.replace(/[^0-9]/g,'') || '') + '?text=' + msg;
      window.open(waLink, '_blank');
    });

    // On load: if demo member exists, prefill
    window.addEventListener('load', ()=>{
      const lm = JSON.parse(localStorage.getItem('lastMember')||'null');
      if(lm){ mobileInput.value = lm.mobile || ''; }
    });

  </script></body>
</html>