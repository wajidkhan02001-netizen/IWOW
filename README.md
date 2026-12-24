
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>IWOW</title>
<style>
body{margin:0;background:#101018;color:white;font-family:Arial}
header{padding:18px;background:#201a32;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:28px;color:#a78bfa;font-weight:bold}
main{max-width:420px;margin:35px auto;padding:20px}
.box{background:#211d30;padding:22px;border-radius:15px}
input{width:100%;box-sizing:border-box;padding:13px;margin:9px 0;background:#333044;color:white;border:1px solid #666;border-radius:8px}
button{padding:12px;border:0;border-radius:8px;background:#8055ec;color:white;font-weight:bold;cursor:pointer;margin:5px 0}
.full{width:100%}
#message{color:#c4b5fd}
.hidden{display:none}
</style>
</head>
<body>
<header>
<div class="logo">▶ IWOW</div>
<button id="logout" class="hidden" onclick="logoutUser()">Logout</button>
</header>

<main>
<div class="box" id="authBox">
<h2>Welcome to IWOW</h2>
<p>Create your account or login</p>
<input id="email" type="email" placeholder="Email address">
<input id="password" type="password" placeholder="Password">
<button class="full" onclick="signup()">Create Account</button>
<button class="full" onclick="login()">Login</button>
<p id="message">Ready to connect!</p>
</div>

<div class="box hidden" id="userBox">
<h2>Welcome to IWOW! 🎉</h2>
<p id="userEmail"></p>
<p>Your account is active.</p>
</div>
</main>

<script type="module">
import { initializeApp } from
"https://www.gstatic.com/firebasejs/12.6.0/firebase-app.js";

import {
 getAuth, createUserWithEmailAndPassword,
 signInWithEmailAndPassword, signOut,
 onAuthStateChanged
} from
"https://www.gstatic.com/firebasejs/12.6.0/firebase-auth.js";

// Replace this configuration with your Firebase Config
const firebaseConfig = {
 apiKey,"AIzaSyAL7m5N-MThjrY6mhq-S-VE5LXlSLHd0SU ",
 authDomain: "iwow-336e5.firebaseapp.com",
 projectId: "iwow-336e5",
 storageBucket: "iwow-336e5.firebasestorage.app ",
 messagingSenderId: "71634838331 ",
 appId: "1:71634838331:web:0e68efa3b9e5bdaa56cd1e "
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);

const emailInput=document.getElementById("email");
const passwordInput=document.getElementById("password");
const message=document.getElementById("message");

window.signup=async function(){
 try{
  const result=await createUserWithEmailAndPassword(
   auth,emailInput.value,passwordInput.value
  );
  message.textContent="Account created successfully!";
 }catch(e){message.textContent=e.message}
};

window.login=async function(){
 try{
  await signInWithEmailAndPassword(
   auth,emailInput.value,passwordInput.value
  );
 }catch(e){message.textContent=e.message}
};

window.logoutUser=async function(){
 await signOut(auth);
};

onAuthStateChanged(auth,user=>{
 document.getElementById("authBox").classList.toggle("hidden",!!user);
 document.getElementById("userBox").classList.toggle("hidden",!user);
 document.getElementById("logout").classList.toggle("hidden",!user);
 if(user) document.getElementById("userEmail").textContent=user.email;
});
</script>
</body>
</html>

