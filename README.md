<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Student Registration Form</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: "Comic Sans MS", cursive, sans-serif;
      background-color: #ffeef5;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }

    .form-container {
      background-color: #fff0f5;
      padding: 30px 40px;
      border-radius: 20px;
      box-shadow: 0 8px 16px rgba(255, 182, 193, 0.4);
      width: 400px;
      position: relative;
      border: 2px dashed #ffb6c1;
    }

    .form-container::before,
    .form-container::after {
      content: '';
      position: absolute;
      width: 60px;
      height: 60px;
      background-size: contain;
      background-repeat: no-repeat;
    }

    .form-container::before {
      top: -30px;
      left: -30px;
      transform: rotate(-20deg);
    }

    .form-container::after {
      bottom: -30px;
      right: -30px;
      transform: rotate(20deg);
    }

    h2 {
      text-align: center;
      color: #ff69b4;
      margin-bottom: 20px;
    }

    label {
      display: block;
      margin-top: 15px;
      color: #d63384;
    }

    input[type="text"],
    input[type="email"],
    input[type="date"],
    select {
      width: 100%;
      padding: 10px;
      border: 2px solid #ffb6c1;
      border-radius: 10px;
      background-color: #fffafc;
      margin-top: 5px;
      font-size: 14px;
    }

    button {
      width: 100%;
      padding: 12px;
      background-color: #ffb6c1;
      border: none;
      border-radius: 10px;
      color: white;
      font-size: 16px;
      margin-top: 20px;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }

    button:hover {
      background-color: #ff69b4;
    }

    .footer {
      text-align: center;
      margin-top: 15px;
      font-size: 12px;
      color: #b05d7e;
    }
  </style>
</head>
<body>
  <div class="form-container">
    <h2> Student Registration </h2>
    <form>
      <label for="name">Full Name</label>
      <input type="text" id="name" name="name" required>

      <label for="email">Email Address</label>
      <input type="email" id="email" name="email" required>

      <label for="dob">Date of Birth</label>
      <input type="date" id="dob" name="dob" required>

      <label for="gender">Gender</label>
      <select id="gender" name="gender" required>
        <option value="">Select</option>
        <option>Female</option>
        <option>Male</option>
        <option>Prefer not to say</option>
      </select>

      <label for="course">Course</label>
      <input type="text" id="course" name="course" required>

      <button type="submit">Register 🎓 </button>
    </form>
    <div class="footer">
     ✨️  We’re excited to have you on board! ✨️
    </div>
  </div>
</body>
</html>
