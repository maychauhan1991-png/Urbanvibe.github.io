# Urbanvibe.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Demo Website</title>
</head>
<body>
  <footer>
    &copy; <span id="year"></span>
  </footer>

  <form id="contactForm">
    <label for="message">Message:</label>
    <textarea id="message" required></textarea>
    <button type="submit">Send</button>
  </form>
  <div id="formMessage"></div>

  <button id="shopBtn">Shop Now</button>

  <section id="products" style="margin-top:1000px;">
    <h2>Products</h2>
    <p>Product details go here...</p>
  </section>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    const form = document.getElementById('contactForm');
    form.addEventListener('submit', e => {
      e.preventDefault();
      document.getElementById('formMessage').textContent = 'Thanks! Your message has been sent (demo).';
      form.reset();
    });
    document.getElementById('shopBtn').addEventListener('click', () => {
      document.getElementById('products').scrollIntoView({behavior:'smooth'});
    });
  </script>
</body>
</html>
