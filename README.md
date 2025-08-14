🌍 Currency Converter
📌 Overview

This is a real-time currency converter web application built using HTML, CSS, and JavaScript (ES Modules).
It allows users to:

    Select source and target currencies

    View country flags dynamically

    Convert amounts instantly using live exchange rates

The app uses:

    @fawazahmed0/currency-api for up-to-date currency exchange rates

    FlagsAPI for fetching flag icons dynamically

🛠️ Technologies Used

    HTML5 — Structure & layout

    CSS3 — Styling (responsive, clean UI)

    JavaScript (ES6 modules) — Dynamic content & API calls

    Currency API — Live exchange rates

    Flags API — Country flag images

📂 Project Structure

text
.
├── Currency.html      # Main HTML UI
├── Currency.css       # Styling for converter UI
├── currency.mjs       # JavaScript logic
├── codes.js     # Mapping of currency codes to country codes
└── README.md

Note: You need an additional codes.js file containing an object like:

js
let countryList = {
  USD: "US",
  INR: "IN",
  EUR: "EU",
  // ... other currency mappings
};

🚀 How to Run

    Clone or Download this repository:

    bash
    git clone https://github.com/Spark143-coder/currency-converter.git

    Make sure Currency.html, Currency.css, currency.mjs, and countryList.js are in the same directory.

    Open Currency.html in any modern browser (Chrome, Firefox, Edge).

    Start converting currencies!

✨ Features

    Dynamic currency dropdowns populated from countryList

    Flag updates when changing currencies

    Live exchange rate calculations

    Validation for empty or negative amounts

    Modern, clean, and fully client-side implementation

🎮 How to Use

    Select the From currency and the To currency.

    Enter the amount you want to convert.

    Click Convert.

    View the converted amount displayed under the form.

📌 Future Enhancements

    Add support for automatic conversion as you type

    Support historical exchange rates

    Dark mode UI

    Mobile-optimized layout with better responsiveness

📝 Notes

    The project is fully frontend and does not require a server.

    Exchange rates come from a free third-party API — may have slight delays in data update.

📜 License

This project is made for educational purposes, personal projects, and portfolio use.