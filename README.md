
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Taste Paradise Restaurant</title>
<style>
  body{font-family:"Times New Roman",serif;margin:16px;color:#111;background:#fff8e6}
  .wrap{max-width:900px;margin:0 auto}
  header{text-align:center}
  h1{font-size:24px;margin:0;font-weight:700}
  p.sub{margin:6px 0 12px;color:#444}
  nav{font-size:13px;text-align:center;margin-bottom:8px}
  nav a{margin:0 6px;text-decoration:underline}
  hr{border:0;height:1px;background:#e0d6b8;margin:12px 0}
  h2{font-size:18px;margin:12px 0 6px}
  table{border-collapse:collapse;width:100%;background:#fff;font-size:14px}
  th,td{border:1px solid #c9bfa0;padding:8px;text-align:left}
  label{display:block;margin-top:8px;font-size:14px}
  input,select,textarea{width:260px;max-width:100%;padding:6px;border:1px solid #c9bfa0;box-sizing:border-box}
  textarea{height:70px}
  button{margin-top:8px;padding:6px 10px}
  .reviews p{margin:8px 0}
  .contact{font-size:13px;margin-top:12px}
  footer{text-align:center;margin-top:18px;font-size:12px;color:#666}
  @media(max-width:520px){input,select,textarea{width:100%}}
</style>
</head>
<body>
<div class="wrap">
  <header>
    <h1>Taste Paradise Restaurant</h1>
    <p class="sub">Welcome to the world of delicious food!</p>
    <nav>
      <a href="#">Menu</a> |
      <a href="#">Reservation</a> |
      <a href="#">Customer Reviews</a>
    </nav>
  </header>

  <hr>

  <section>
    <h2>Our Menu</h2>
    <table>
      <tr><th>Dish Name</th><th>Description</th><th>Price</th></tr>
      <tr><td>Paneer Butter Masala</td><td>Creamy tomato gravy with soft paneer cubes</td><td>₹180</td></tr>
      <tr><td>Veg Biryani</td><td>Fragrant rice cooked with fresh vegetables and spices</td><td>₹150</td></tr>
      <tr><td>Masala Dosa</td><td>Crispy dosa filled with spicy mashed potatoes</td><td>₹90</td></tr>
      <tr><td>Cold Coffee</td><td>Chilled coffee with vanilla ice cream</td><td>₹80</td></tr>
    </table>
  </section>

  <section>
    <h2>Online Reservation</h2>
    <form onsubmit="alert('Reservation submitted (demo)'); return false;">
      <label>Full Name:
        <input type="text" name="name" />
      </label>
      <label>Number of People:
        <input type="number" name="people" min="1" />
      </label>
      <label>Date:
        <input type="date" name="date" />
      </label>
      <label>Time:
        <select name="time">
          <option>-- select --</option>
          <option>11:00 AM</option>
          <option>12:30 PM</option>
          <option>02:00 PM</option>
          <option>07:00 PM</option>
          <option>09:00 PM</option>
        </select>
      </label>
      <label>Special Request:
        <textarea name="note"></textarea>
      </label>
      <button type="submit">Reserve Now</button>
    </form>
  </section>

  <hr>

  <section class="reviews">
    <h2>Customer Reviews</h2>
    <p><strong>Riya Sharma:</strong> "The food was awesome and the service was great!"</p>
    <p><strong>Arjun Verma:</strong> "I loved the Paneer Butter Masala. Highly recommended!"</p>
    <p><strong>Sneha Patel:</strong> "Nice atmosphere and tasty dishes at reasonable prices."</p>
  </section>

  <hr>

  <section class="contact">
    <h2>Contact Us</h2>
    <p><strong>Taste Paradise</strong></p>
    <p><strong>Address:</strong> Ghaziabad, India</p>
    <p><strong>Phone:</strong> 7982737536</p>
    <p><strong>Email:</strong> <a href="mailto:dev069975@gmail.com">dev069975@gmail.com</a></p>
  </section>

  <footer>© 2025 Taste Paradise Restaurant</footer>
</div>
</body>
</html>
