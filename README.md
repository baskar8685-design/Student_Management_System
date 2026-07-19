                                         STUDENT_DATABASE_MANAGEMENT_SYSTEM           
HTML CODE:

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>login from HTML and CSS | cohedal</title>
    <link rel="stylesheet" href="style.css">
    <link href="https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css" rel="stylesheet"> 
</head>
<body>
    <hearder>
        <background img src="C:\Users\baska\Downloads\ChatGPT Image Jul 19, 2026, 01_57_49 AM.png" alt="Logo" width="500" height="500">
    </hearder>
    <div class="wrapper">
        <from action="">
            <h1>LOGIN</h1>
            <div class="input-box">
                <input type="text" placeholder="Username"
                  required>   
                </div>
                <div class="input-box">
                    <input type="Password"
                    placeholder="Password" required> 
                </div>
                <div class="remember-forgot">
                    <label><input type="checkbox"> Remember me</label>
                    <a href="#">Forgot Password?</a>
                </div>
                <button type="submit" class="btn">Login</button>

                <div class="register-link">
                    <p>Don't have an account? <a href="#">Register</a></p>
                </div>
            </from>
        </div>
       
    </body>
</html>



           STUDENT_DATABASE_MANAGEMENT_SYSTEM 

CSS CODE:


  *{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    display:flex;
    justify-content:center;
    align-items:center;
    min-height:100vh;
    background-image: url("C:\\Users\\baska\\Downloads\\ChatGPT Image Jul 19, 2026, 06_30_59 AM.png");
    background-size: cover;
    background-position: center;
}
    

.wrapper{
    width:420px;

    background:rgba(255,255,255,0.12);

    border:2px solid rgba(255,255,255,.2);

    backdrop-filter:blur(15px);

    box-shadow:0 8px 32px rgba(0,0,0,.3);

    color:#fff;

    border-radius:20px;

    padding:40px;
}

.wrapper h1{
    font-size:36px;
    text-align:center;
    margin-bottom:25px;
}

.input-box{
    width:100%;
    height:55px;
    margin:25px 0;
}

.input-box input{

    width:100%;
    height:100%;

    background:transparent;

    border:2px solid rgba(255,255,255,.3);

    border-radius:40px;

    outline:none;

    color:#fff;

    font-size:16px;

    padding:20px;
}

.input-box input::placeholder{
    color:#fff;
}

.remember-forgot{

    display:flex;

    justify-content:space-between;

    font-size:14px;

    margin:20px 0;
}

.remember-forgot a{

    color:#fff;

    text-decoration:none;
}

.remember-forgot a:hover{

    text-decoration:underline;
}

.btn{

    width:100%;

    height:50px;

    border:none;

    outline:none;

    border-radius:40px;

    background:#fff;

    color:#5d2ec9;

    font-size:18px;

    font-weight:600;

    cursor:pointer;

    transition:.3s;
}

.btn:hover{

    background:#7c3aed;

    color:white;
}

.register-link{

    text-align:center;

    margin-top:25px;

    font-size:15px;
}

.register-link a{

    color:#fff;

    font-weight:600;

    text-decoration:none;
}

.register-link a:hover{

    text-decoration:underline;
}




