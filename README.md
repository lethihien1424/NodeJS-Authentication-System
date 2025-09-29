
Node.js Authentication System

Hệ thống đăng nhập/đăng ký hoàn chỉnh bằng Node.js, Express và MongoDB, hỗ trợ: Email sign-up, Google sign-in, logout, reset password, bảo mật mật khẩu, reCAPTCHA.

Live Site

Truy cập trang

Tính năng chính

Đăng ký/Đăng nhập bằng Email

Đăng nhập/Đăng ký Google

Logout & Reset password

Bảo mật mật khẩu

Password validation

reCAPTCHA chống bot

Env Variables

Tạo file .env với các biến sau:

PORT=3000
DB_URL=mongodb://localhost:27017/authdatabase
CLIENT_ID=your_client_id
CLIENT_SECRET=your_client_secret
EMAIL=your_email@gmail.com
PASSWORD=your_gmail_password
RECAPTCHA_SECRET_KEY=your_recaptcha_secret_key
CLIENT_URL=http://localhost:3000/auth/login/success

Cấu trúc thư mục
node-authentication/
├── config/
├── controllers/
├── models/
├── routes/
├── views/
├── public/
│   └── results/1.png ... 11.png
├── app.js
├── package.json
├── .env
└── .gitignore

Cài đặt
git clone https://github.com/your-username/nodejs-authentication-system.git
cd node-authentication-system
npm install
npm start


Truy cập: http://localhost:3000

Dependencies

Express.js, MongoDB, Passport.js, bcrypt, express-session, express-ejs-layouts, dotenv, nodemailer

## Screenshots
![](public/results/1.png)
![](public/results/1.1.png)
![](public/results/2.png)
![](public/results/3.png)
![](public/results/3.1.png)
![](public/results/4.png)
![](public/results/5.png)
![](public/results/6.png)
![](public/results/7.png)
![](public/results/8.png)
![](public/results/9.png)
![](public/results/10.png)
![](public/results/11.png)
![](public/results/12.png)
![](public/results/13.png)# NodeJS-Authentication-System
