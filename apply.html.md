<!DOCTYPE html>

<html lang="en">



<head>



&#x20;   <meta charset="UTF-8">

&#x20;   <meta name="viewport" content="width=device-width, initial-scale=1.0">



&#x20;   <title>Apply Now</title>



&#x20;   <link rel="stylesheet" href="style.css">



</head>



<body>



<section class="form-section">



&#x20;   <div class="form-box">



&#x20;       <img src="logo.png" class="form-logo">



&#x20;       <h2>Admission Form</h2>



&#x20;       <form id="admissionForm">



&#x20;           <input

&#x20;           type="text"

&#x20;           id="name"

&#x20;           placeholder="Enter Full Name"

&#x20;           required>



&#x20;           <input

&#x20;           type="tel"

&#x20;           id="mobile"

&#x20;           placeholder="Enter Mobile Number"

&#x20;           required>



&#x20;           <input

&#x20;           type="text"

&#x20;           id="city"

&#x20;           placeholder="Enter City"

&#x20;           required>



&#x20;           <input

&#x20;           type="email"

&#x20;           id="email"

&#x20;           placeholder="Enter Email ID"

&#x20;           required>



&#x20;           <button type="submit" class="submit-btn">

&#x20;               Submit Application

&#x20;           </button>



&#x20;       </form>



&#x20;   </div>



</section>



<script>



document

.getElementById("admissionForm")

.addEventListener("submit", function(e){



&#x20;   e.preventDefault();



&#x20;   let name =

&#x20;   document.getElementById("name").value;



&#x20;   let mobile =

&#x20;   document.getElementById("mobile").value;



&#x20;   let city =

&#x20;   document.getElementById("city").value;



&#x20;   let email =

&#x20;   document.getElementById("email").value;



&#x20;   let message =

`New Admission Enquiry



Name: ${name}

Mobile: ${mobile}

City: ${city}

Email: ${email}`;



&#x20;   let whatsappURL =

`https://wa.me/919768168103?text=${encodeURIComponent(message)}`;



&#x20;   window.open(whatsappURL, "\_blank");



});



</script>



</body>



</html>

