Welcome to the dummy-art-website wiki!
<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dummy Art Creations</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f5f5f5;
            color: #333;
        }

        header {
            background: #333;
            color: #fff;
            padding: 20px 0;
            text-align: center;
        }

        nav {
            text-align: center;
            background: #444;
        }

        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            padding: 14px 0;
            display: inline-block;
        }

        nav a:hover {
            background: #555;
        }

        .container {
            max-width: 1000px;
            margin: 40px auto;
            padding: 0 20px;
        }

        h1, h2 {
            text-align: center;
        }

        .gallery {
            display: flex;
            flex-wrap: wrap;
            gap: 15px;
            justify-content: center;
        }

        .gallery img {
            max-width: 300px;
            border-radius: 5px;
        }

        footer {
            text-align: center;
            padding: 20px 0;
            background: #333;
            color: white;
            margin-top: 40px;
        }

        .contact-form {
            max-width: 600px;
            margin: 0 auto;
        }

        .contact-form input,
        .contact-form textarea {
            width: 100%;
            margin: 10px 0;
            padding: 10px;
            border-radius: 3px;
            border: 1px solid #ccc;
        }

        .contact-form button {
            background: #333;
            color: white;
            border: none;
            padding: 10px 20px;
            cursor: pointer;
            border-radius: 3px;
        }

        .contact-form button:hover {
            background: #555;
        }
    </style>
</head>

<body>

    <header>
        <h1>Dummy Art Creations</h1>
        <p>Your trusted source for unique dummy art and sculptures</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#services">Services</a>
        <a href="#gallery">Gallery</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container" id="home">
        <h2>Welcome to Dummy Art Creations</h2>
        <p>We specialize in creating realistic and creative dummy art for businesses, exhibitions, and personal projects. Our goal is to help you attract attention with eye-catching dummy models.</p>
    </div>

    <div class="container" id="about">
        <h2>About Us</h2>
        <p>Dummy Art Creations was founded by passionate artists who believe in combining art and creativity to provide businesses and individuals with innovative dummy designs. We offer customized solutions to suit every need.</p>
    </div>

    <div class="container" id="services">
        <h2>Our Services</h2>
        <ul>
            <li>Custom Dummy Sculptures</li>
            <li>Event Props and Displays</li>
            <li>Dummy Models for Photography</li>
            <li>Dummy Repair and Maintenance</li>
        </ul>
    </div>

    <div class="container" id="gallery">
        <h2>Gallery</h2>
        <div class="gallery">
            <img src="https://via.placeholder.com/300x200?text=Dummy+1" alt="Dummy Art 1">
            <img src="https://via.placeholder.com/300x200?text=Dummy+2" alt="Dummy Art 2">
            <img src="https://via.placeholder.com/300x200?text=Dummy+3" alt="Dummy Art 3">
            <img src="https://via.placeholder.com/300x200?text=Dummy+4" alt="Dummy Art 4">
        </div>
    </div>

    <div class="container" id="contact">
        <h2>Contact Us</h2>
        <form class="contact-form">
            <input type="text" name="name" placeholder="Your Name" required />
            <input type="email" name="email" placeholder="Your Email" required />
            <textarea name="message" rows="5" placeholder="Your Message" required></textarea>
            <button type="submit">Send Message</button>
        </form>
    </div>

    <footer>
        <p>&copy; 2025 Dummy Art Creations | Made with ❤️</p>
    </footer>

</body>

</html>
