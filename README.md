<!DOCTYPE html>
<html lang="km">
<head>
    <meta charset="UTF-8">
    <title>សូមអញ្ជើញ | Lengnimol Event</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <div class="container">
        <h1>💖 កម្មវិធីពិធីភ្ជាប់ពាក្យ 💖</h1>
        <h2 id="guest">សូមអញ្ជើញ: Guest</h2>
        <p> សុជា & ស្រីអូន សូមអញ្ជើញអ្នកចូលរួមនៅថ្ងៃ អាទិត្យ ទី12 ខែមេសា ២០២៦</p>
        <p>⏰ ម៉ោង: 10:00 AM</p>
        <p>📍 ទីតាំង: ស្រុកត្រាំកក់ តាកែវ</p>
    </div>

    <script>
        // Read the "to" parameter from the URL
        let params = new URLSearchParams(window.location.search);
        let guestName = params.get("to");
        if (guestName) {
            document.getElementById("guest").textContent = "សូមអញ្ជើញ: " + decodeURIComponent(guestName);
        }
    </script>
</body>
</html>
