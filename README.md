# Registration

<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Registration Window</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background-color: #f6f6f6;
      margin: 0;
      padding: 20px;
    }
    fieldset {
      background-color: white;
      padding: 20px;
      border-radius: 10px;
      border: 2px solid #ccc;
      max-width: 600px;
      margin: auto;
      box-shadow: 0px 4px 10px rgba(0,0,0,0.1);
    }
    h1 {
      text-align: center;
      color: red;
    }
    label {
      display: block;
      margin-top: 10px;
      font-weight: bold;
    }
    input, textarea, select {
      width: 100%;
      padding: 8px;
      margin-top: 5px;
      border: 1px solid #ccc;
      border-radius: 5px;
    }
    button {
      background: crimson;
      color: white;
      padding: 12px;
      border: none;
      border-radius: 8px;
      cursor: pointer;
      margin-top: 15px;
      width: 100%;
      font-size: 16px;
    }
    button:hover {
      background: darkred;
    }
    .gender {
      display: flex;
      gap: 15px;
      margin-top: 5px;
    }
    fieldset {
  position: relative;     /* makes it a container */
  padding-top: 60px;      /* space for marquee */
  overflow: hidden;       /* restrict scrolling inside */
}

fieldset {
  position: relative;
  padding-top: 20px;
  overflow: hidden;   /* keeps scroll inside */
}

h1 {
  text-align: center;
  color: red;
  margin-bottom: 15px;
}

.marquee {
  display: block;
  width: 100%;
  text-align: center;
  font-size: 20px;
  font-weight: bold;
  color: maroon;
  background: #ffe6e6;
  border-radius: 5px;
  padding: 6px 0;
  margin-bottom: 20px;
  white-space: nowrap;
  overflow: hidden;
  animation: slide 8s linear infinite;
}

@keyframes slide {
  from { transform: translateX(100%); }
  to   { transform: translateX(-100%); }
}


  </style>
</head>
<body>
  <fieldset>
    <h1><u>Registration Form</u></h1>
    <div class="marquee">📢 ENROLL NOW 📢</div>

    <form action="#" method="post">
      <form action="process.php" method="post" enctype="multipart/form-data">
      <label for="fullname">Full Name:</label>
      <input type="text" id="fullname" placeholder="Enter Your Full Name" required>

      <label for="fathersname">Father's Name:</label>
      <input type="text" id="fathersname" placeholder="Enter Father's Name" required>

      <label for="mothersname">Mother's Name:</label>
      <input type="text" id="mothersname" placeholder="Enter Mother's Name" required>

      <label for="dob">Date Of Birth:</label>
      <input type="date" id="dob" placeholder="DD\MM\YYYY" required>

      <fieldset>
        <legend><b>Gender:</b></legend>
        <div class="gender">
          <label><input type="radio" name="gender" value="male" required> Male</label>
          <label><input type="radio" name="gender" value="female" required> Female</label>
          <label><input type="radio" name="gender" value="other" required> Other</label>
        </div>
      </fieldset>

      <h3>Contact Details</h3>
      <label for="phone">Phone Number:</label>
      <input type="tel" id="phone" placeholder="+91 XXXXX XXXXX" required>

      <label for="email">E-mail ID:</label>
      <input type="email" id="email" placeholder="abc@email.com" required>

      <label for="address">Address:</label>
      <textarea id="address" rows="4" placeholder="Enter your address"></textarea>

      <label for="karateType">Type of Karate:</label>
      <select id="karateType" required>
        <option value="">-- Select --</option>
        <option>Shotokan-Ryu</option>
        <option>Shito-Ryu</option>
        <option>Goju-Ryu</option>
        <option>Wado-Ryu</option>
        <option>Kyokushin-Ryu</option>
        <option>Isshin-Ryu</option>
        <option>Uechi-Ryu</option>
        <option>Shorin-Ryu</option>
        <option>Shindo Jinen-Ryu</option>
        <option>Shukokai Ryu</option>
        <option>Gosoku Ryu</option>
        <option>Shuri-Ryu</option>
        <option>Chito-Ryu</option>
      </select>

      <label for="weapon">Weapon Training:</label>
      <select id="weapon">
        <option value="">-- Select --</option>
        <option>Nunchaku</option>
        <option>Sword</option>
        <option>SAI</option>
        <option>Stick</option>
      </select>

      <h3>Documents</h3>
      <label for="aadhaar">Upload Aadhaar Card:</label>
      <input type="file" id="aadhaar" required>

      <button type="submit">SUBMIT</button>
    </form>
  </fieldset>
</body>
</html>
