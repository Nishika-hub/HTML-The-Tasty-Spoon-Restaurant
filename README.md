# HTML-The-Tasty-Spoon-Restaurant
<!DOCTYPE html>
<html>
<head>
    <title>The Tasty Spoon Restaurant</title>
    <style>
        /* Very basic CSS */
        body {
            font-family: Arial, sans-serif;
            background-color: burlywood;
            margin: 0;
            padding: 20px;
        }

        header {
            background-color: coral;
            color:cornsilk;
            padding: 10px;
            text-align: center;
        }

        nav ul {
            list-style-type: none; /* Removes bullets */
            padding: 0;
        }

        nav ul li {
            display: inline;
            margin: 0 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        section {
            background-color: white;
            padding: 20px;
            margin-bottom: 20px;
            border: 1px solid #ddd;
        }

        h2 {
            border-bottom: 2px solid #333;
            padding-bottom: 10px;
        }

        
        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 10px;
        }

        table, th, td {
            border: 1px solid black;
        }

        th, td {
            padding: 10px;
            text-align: left;
            vertical-align: middle; 
        }

        th {
            background-color: #eee;
        }

        
        input, textarea, select {
            margin-bottom: 10px;
            width: 50%;
            padding: 5px;
        }
        
        
        td img {
            display: block;
            margin: auto;
        }
    </style>
</head>
<body>

    <header>
        <h1>The Tasty Spoon</h1>
        <nav>
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#menu">Menu</a></li>
                <li><a href="#reservation">Reservation</a></li>
                <li><a href="#reviews">Reviews</a></li>
            </ul>
        </nav>
    </header>

    <hr>

    <section id="home">
        <h2>Welcome</h2>
        <p>Welcome to The Tasty Spoon. We serve fresh food made with love. Experience the best taste in town.</p>
        <img src="https://i.pinimg.com/1200x/f2/8f/82/f28f8286b96fb9dc51a950ff28435c9d.jpg" alt="Restaurant Banner" width="100%" height="20%">
    </section>

    <section id="menu">
        <h2>Our Menu</h2>
        <p>Here are our daily specials:</p>
        
        <table>
            <thead>
                <tr>
                    <th>Image</th> <th>Item Name</th>
                    <th>Description</th>
                    <th>Price</th>
                </tr>
            </thead>
            <tbody>
                <tr>
                    <td><img src="https://www.unileverfoodsolutions.com.sg/dam/global-ufs/mcos/SEA/calcmenu/recipes/SG-recipes/vegetables-&-vegetable-dishes/%E7%BB%8F%E5%85%B8%E8%8A%9D%E5%A3%AB%E6%B1%89%E5%A0%A1/main-header.jpg" alt="Burger Image" width="100"></td>
                    <td>Classic Burger</td>
                    <td>Beef patty with cheese and lettuce</td>
                    <td>40.00 Rs</td>
                </tr>
                <tr>
                    <td><img src="https://img.freepik.com/free-photo/plate-fettuccine-alfredo-with-fresh-parsley_9975-124881.jpg?semt=ais_hybrid&w=740&q=80" alt="Pasta Image" width="100"></td>
                    <td>Pasta Alfredo</td>
                    <td>Creamy white sauce pasta</td>
                    <td>80.00Rs</td>
                </tr>
                <tr>
                    <td><img src="https://holycowvegan.net/wp-content/uploads/2025/11/chole-bhature-4.jpg" alt="Chole Bhature Image" width="100"></td>
                    <td>Chole Bhature</td>
                    <td>Served with vegetables</td>
                    <td>60.00Rs</td>
                </tr>
                <tr>
                    <td><img src="https://api.floraindia.com/upload/NIWHjj52241754041542318.webp" alt="Cake Image" width="100"></td>
                    <td>Chocolate Cake</td>
                    <td>Rich dark chocolate dessert</td>
                    <td>250.00Rs</td>
                </tr>
            </tbody>
        </table>
    </section>

    <section id="reservation">
        <h2>Book a Table</h2>
        <form>
            <label for="name">Your Name:</label><br>
            <input type="text" id="name" name="name" placeholder="Enter your full name"><br><br>

            <label for="email">Email Address:</label><br>
            <input type="email" id="email" name="email" placeholder="example@mail.com"><br><br>

            <label for="guests">Number of Guests:</label><br>
            <input type="number" id="guests" name="guests" min="1" max="10"><br><br>

            <label for="date">Date:</label><br>
            <input type="date" id="date" name="date"><br><br>

            <input type="submit" value="Confirm Reservation">
        </form>
    </section>

    <section id="reviews">
        <h2>Customer Reviews</h2>
        <ul>
            <li>
                <strong>John Doe:</strong> "The pasta was amazing! Highly recommended."
            </li>
            <br>
            <li>
                <strong>Sarah Smith:</strong> "Great service and nice atmosphere. I will come back."
            </li>
            <br>
            <li>
                <strong>Mike Ross:</strong> "The burger was good, but the service was a bit slow."
            </li>
        </ul>
    </section>

    <footer>
        <p>Copyright 2024 The Tasty Spoon</p>
    </footer>

</body>
</html>
