# Hotel-bill-booking-system
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hotel Bill Booking System</title>

<style>
    * {
        box-sizing: border-box;
        font-family: Arial, sans-serif;
    }

    body {
        margin: 0;
        background: linear-gradient(135deg, #667eea, #764ba2);
        min-height: 100vh;
        padding: 30px;
    }

    .container {
        max-width: 850px;
        margin: auto;
        background: white;
        padding: 30px;
        border-radius: 15px;
        box-shadow: 0 10px 30px rgba(0,0,0,0.25);
    }

    h1 {
        text-align: center;
        color: #4b3f72;
        margin-bottom: 25px;
    }

    .hotel-name {
        text-align: center;
        color: #777;
        margin-top: -15px;
        margin-bottom: 25px;
    }

    .form {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 15px;
    }

    .full {
        grid-column: 1 / 3;
    }

    label {
        font-weight: bold;
        color: #444;
        display: block;
        margin-bottom: 5px;
    }

    input, select {
        width: 100%;
        padding: 11px;
        border: 1px solid #ccc;
        border-radius: 7px;
        font-size: 15px;
    }

    button {
        width: 100%;
        padding: 13px;
        margin-top: 20px;
        border: none;
        border-radius: 7px;
        background: #5b4bc4;
        color: white;
        font-size: 17px;
        cursor: pointer;
    }

    button:hover {
        background: #4636a5;
    }

    #bill {
        display: none;
        margin-top: 30px;
        border-top: 3px solid #5b4bc4;
        padding-top: 20px;
    }

    .bill-header {
        text-align: center;
    }

    .bill-details {
        display: grid;
        grid-template-columns: 1fr 1fr;
        gap: 8px;
        margin: 20px 0;
    }

    table {
        width: 100%;
        border-collapse: collapse;
        margin-top: 15px;
    }

    th, td {
        padding: 12px;
        border: 1px solid #ddd;
        text-align: left;
    }

    th {
        background: #5b4bc4;
        color: white;
    }

    .total {
        text-align: right;
        font-size: 20px;
        font-weight: bold;
        margin-top: 20px;
        color: #333;
    }

    .print-btn {
        background: #28a745;
    }

    @media print {
        body {
            background: white;
            padding: 0;
        }

        .container {
            box-shadow: none;
        }

        .form, button {
            display: none;
        }

        #bill {
            display: block !important;
        }
    }
</style>
</head>

<body>

<div class="container">

    <h1>🏨 Hotel Bill Booking</h1>
    <div class="hotel-name">Grand Palace Hotel</div>

    <div class="form">

        <div>
            <label>Customer Name</label>
            <input type="text" id="name" placeholder="Enter customer name">
        </div>

        <div>
            <label>Phone Number</label>
            <input type="text" id="phone" placeholder="Enter phone number">
        </div>

        <div>
            <label>Check-in Date</label>
            <input type="date" id="checkin">
        </div>

        <div>
            <label>Check-out Date</label>
            <input type="date" id="checkout">
        </div>

        <div>
            <label>Room Type</label>
            <select id="room">
                <option value="1000">Single Room - ₹1000/day</option>
                <option value="1800">Double Room - ₹1800/day</option>
                <option value="2500">Deluxe Room - ₹2500/day</option>
                <option value="3500">Suite Room - ₹3500/day</option>
            </select>
        </div>

        <div>
            <label>Number of Rooms</label>
            <input type="number" id="rooms" value="1" min="1">
        </div>

        <div>
            <label>Food Charges (₹)</label>
            <input type="number" id="food" value="0" min="0">
        </div>

        <div>
            <label>Other Charges (₹)</label>
            <input type="number" id="other" value="0" min="0">
        </div>

        <div class="full">
            <button onclick="generateBill()">Generate Hotel Bill</button>
        </div>

    </div>

    <div id="bill">

        <div class="bill-header">
            <h2>GRAND PALACE HOTEL</h2>
            <p>Hotel Booking & Billing Receipt</p>
        </div>

        <div class="bill-details">
            <div><b>Customer:</b> <span id="bName"></span></div>
            <div><b>Phone:</b> <span id="bPhone"></span></div>
            <div><b>Check-in:</b> <span id="bCheckin"></span></div>
            <div><b>Check-out:</b> <span id="bCheckout"></span></div>
        </div>

        <table>
            <thead>
                <tr>
                    <th>Description</th>
                    <th>Amount</th>
                </tr>
            </thead>

            <tbody>
                <tr>
                    <td id="roomDescription"></td>
                    <td>₹<span id="roomAmount"></span></td>
                </tr>

                <tr>
                    <td>Food Charges</td>
                    <td>₹<span id="foodAmount"></span></td>
                </tr>

                <tr>
                    <td>Other Charges</td>
                    <td>₹<span id="otherAmount"></span></td>
                </tr>

                <tr>
                    <td>GST (5%)</td>
                    <td>₹<span id="gstAmount"></span></td>
                </tr>
            </tbody>
        </table>

        <div class="total">
            Grand Total: ₹<span id="grandTotal"></span>
        </div>

        <button class="print-btn" onclick="window.print()">
            🖨️ Print Bill
        </button>

    </div>

</div>

<script>
function generateBill() {

    let name = document.getElementById("name").value;
    let phone = document.getElementById("phone").value;
    let checkin = document.getElementById("checkin").value;
    let checkout = document.getElementById("checkout").value;

    let roomPrice = Number(document.getElementById("room").value);
    let rooms = Number(document.getElementById("rooms").value);
    let food = Number(document.getElementById("food").value);
    let other = Number(document.getElementById("other").value);

    if (!name || !phone || !checkin || !checkout) {
        alert("Please fill all customer and date details.");
        return;
    }

    let start = new Date(checkin);
    let end = new Date(checkout);

    let days = Math.ceil((end - start) / (1000 * 60 * 60 * 24));

    if (days <= 0) {
        alert("Check-out date must be after check-in date.");
        return;
    }

    let roomTotal = roomPrice * rooms * days;
    let subtotal = roomTotal + food + other;
    let gst = subtotal * 0.05;
    let total = subtotal + gst;

    document.getElementById("bName").innerText = name;
    document.getElementById("bPhone").innerText = phone;
    document.getElementById("bCheckin").innerText = checkin;
    document.getElementById("bCheckout").innerText = checkout;

    document.getElementById("roomDescription").innerText =
        "Room Charges (" + days + " day(s), " + rooms + " room(s))";

    document.getElementById("roomAmount").innerText = roomTotal.toFixed(2);
    document.getElementById("foodAmount").innerText = food.toFixed(2);
    document.getElementById("otherAmount").innerText = other.toFixed(2);
    document.getElementById("gstAmount").innerText = gst.toFixed(2);
    document.getElementById("grandTotal").innerText = total.toFixed(2);

    document.getElementById("bill").style.display = "block";
}
</script>

</body>
</html>
