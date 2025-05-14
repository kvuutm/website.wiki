  <!DOCTYPE html>
  <html lang="en">
  <head>
    <meta charset="UTF-8">
    <title>Workshop Registration</title>
    <style>
      body {
        font-family: Arial, sans-serif;
        padding: 100px;
        background-image: url("https://i.pinimg.com/736x/a2/30/28/a230281b3d2bbdde46f34fb97b6b4040.jpg");
        background-attachment: fixed;
      }

      h1, h2 {
        text-align: center;
      }

      .day-section {
        background: #ffffffcc;
        border-radius: 12px;
        padding: 20px;
        margin-bottom: 30px;
        box-shadow: 0 0 10px rgba(0,0,0,0.1);
      }

      .session {
        margin-bottom: 20px;
      }

      .workshop {
        background: #e4f1f5;
        border-radius: 8px;
        padding: 10px;
        margin-top: 10px;
      }

      .workshop input {
        margin-right: 10px;
      }

      input[type="text"],
      input[type="email"] {
        width: 100%;
        background-color: #e4f1f5;
        padding: 10px;
        margin-bottom: 10px;
        border-radius: 8px;
        border: 1px solid #ffffff;
      }

      button {
        display: block;
        margin: 20px auto;
        padding: 12px 30px;
        background: #e4f1f5;
        color: #000000;
        border: none;
        border-radius: 20px;
        font-size: large;
        cursor: pointer;
      }

      button:hover {
        background: #e4f1f5;
      }

      .message {
        text-align: center;
        font-weight: bold;
        margin-top: 20px;
      }

      .message.success {
        color: green;
      }

      .message.error {
        color: red;
      }
    </style>
  </head>
  <body>

  <img src="https://univ-cotedazur.fr/medias/photo/vignette-2-lignes2_1668693930108-jpg?ID_FICHE=1167756"
      alt="Logo"
      style="position: absolute; top: 18px; left: 20px; height: 80px;">
  <img src="https://i.pinimg.com/736x/cf/67/25/cf67253e17eb2c6ce9136d05cdb7b0ca.jpg"
      alt="Logo"
      style="position: absolute; top: 0px; right: 20px; height: 160px;">

  <h1>Workshop Registration</h1>
  <p style="text-align: center;"><b>Select one workshop per time slot – Maximum 43 participants per workshop</b></p>



    <!-- MONDAY -->
    <div class="day-section">
      <h2>Monday 16th June – Current and Future Trends of Digital Transformation</h2>
      <div class="session">
        <strong>2 PM - 3 PM:</strong><br>
        <div class="workshop"><input type="radio" name="monday-14" required> <b>Continuous assessment in the age of generative AI: Rethinking evaluation strategies</b> (Simon Carolan)</div>
        <div class="workshop"><input type="radio" name="monday-14"> <b>How to approach digital transformation in higher education
        </b> (JISC)</div>
        <div class="workshop"><input type="radio" name="monday-14"> <b>Shaping tomorrow: Current and future trends in digital transformation for higher education in healthcare</b> (Stéphanie Lopez)</div>
      </div>
      <div class="session">
        <strong>3 PM - 4 PM:</strong><br>
        <div class="workshop"><input type="radio" name="monday-15" required> <b>The Power of social media in higher education marketing</b> (Hanna Huuskonen)</div>
        <div class="workshop"><input type="radio" name="monday-15"> <b>Digital transformation in teachers’ work: Evolving from ‘Egosystems’ to learning ecosystems</b> (Irma Kunnari)</div>
        <div class="workshop"><input type="radio" name="monday-15"> <b> COIL and the AI Revolution: Reimagining virtual exchange for professional development</b> (Osvaldo Succi Jr)</div>
      </div>
    </div>

    <!-- TUESDAY -->
    <div class="day-section">
      <h2>Tuesday 17th June – Role of Digital Transformation in Research, Strategy, and Management</h2>
      <div class="session">
        <strong>2 PM - 3 PM:</strong><br>
        <div class="workshop"><input type="radio" name="tuesday-14" required> <b>New organizational practices induced by digital technologies in higher education (part 1)</b> (Adel Ben Youssef)</div>
        <div class="workshop"><input type="radio" name="tuesday-14"> <b>Digital credentials: empowering lifelong learning in higher education institutions</b> (Lyubov Stafyeyeva)</div>
        <div class="workshop"><input type="radio" name="tuesday-14"> <b> Rethinking digital transformation: From big budgets to smart solutions</b> (Geetanjali Shrivastava)</div>
      </div>
      <div class="session">
        <strong>3 PM - 4 PM:</strong><br>
        <div class="workshop"><input type="radio" name="tuesday-15" required> <b>New organizational practices induced by digital technologies in higher education (part 2)</b> (Adel Ben Youssef)</div>
        <div class="workshop"><input type="radio" name="tuesday-15"> <b> Powering digital transformation through co-creation: Practical tools for higher education institutions</b> (Julia Reinhard)</div>
        <div class="workshop"><input type="radio" name="tuesday-15"> <b>Enhancing AI literacy</b> (Jochen Dickel)</div>
      </div>
    </div>

    <!-- WEDNESDAY -->
    <div class="day-section">
      <h2>Wednesday 18th June – Tech and Platforms for Digital Transformation</h2>
      <div class="session">
        <strong>2 PM - 3 PM:</strong><br>
        <div class="workshop"><input type="radio" name="wednesday-14" required> <b>Digital environments for student life</b> (Apostolos Altiparmakis)</div>
        <div class="workshop"><input type="radio" name="wednesday-14"> <b>AI in Education: Navigating challenges, gaps, and  biases - Part 1</b> (Laura Franco-Ramirez)</div>
        <div class="workshop"><input type="radio" name="wednesday-14"> <b>AI-Powered course design: Leveraging generative AI at every stage of learning design </b> (Simon Carolan)</div>
      </div>
      <div class="session">
        <strong>3 PM - 4 PM:</strong><br>
        <div class="workshop"><input type="radio" name="wednesday-15" required> <b>The AI Revolution in higher education: Rethinking classroom and digital culture</b> (Robin Couture)</div>
        <div class="workshop"><input type="radio" name="wednesday-15"> <b> Connecting researchers: Breaking silos with digital tools</b> (John Rowell)</div>
        <div class="workshop"><input type="radio" name="wednesday-15"> <b>AI in Education: Navigating challenges, gaps, and  biases - Part 2</b> (Laura Franco-Ramirez)</div>
      </div>
    </div><br>

    <form id="registrationForm">

      <!-- FORMULAIRE D'INSCRIPTION  -->
      <div class="day-section">
        <h2>Personal Information</h2>
        <label for="firstName"><b>First Name:</b></label>
        <input type="text" id="firstName" name="firstName" required>
    
        <label for="lastName"><b>Last Name:</b></label>
        <input type="text" id="lastName" name="lastName" required>
    
        <label for="email"><b>Email:</b></label>
        <input type="email" id="email" name="email" required>
        <br><br>
      </div>

      <div class="day-section">
        <h2>Optional Activity</h2>
        <p><strong><b>Would you be interested in a guided tour of Nice?</b></strong></p> <br>
        <p><b>If you are interested:</b> <a href="https://forms.office.com/e/csBuuvL5iu" target="_blank"><b><mark>Sign up here</mark></b></a></p>
      </div>
      

    <button type="submit"><b>Submit Registration</b></button>
    <div class="message" id="confirmationMessage"></div>
  </form>

  <!-- SCRIPT FDP - Anti double inscription -->
  <script>
    document.getElementById('registrationForm').addEventListener('submit', function(e) {
      e.preventDefault();

      const email = document.getElementById('email').value.trim().toLowerCase();
      const usedEmails = JSON.parse(localStorage.getItem('registeredEmails')) || [];

      const messageBox = document.getElementById('confirmationMessage');

      if (usedEmails.includes(email)) {
        messageBox.textContent = "⚠️ This email has already been used to register (1 registration per email only).";
        messageBox.className = "message error";
      } else {
        usedEmails.push(email);
        localStorage.setItem('registeredEmails', JSON.stringify(usedEmails));
        messageBox.textContent = "✅ Your registration has been successfully submitted!";
        messageBox.className = "message success";
        document.getElementById('registrationForm').reset();
      }
    });
  </script>

  </body>
  </html>
