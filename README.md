# JavaScript API Fetching Project

This project demonstrates the use of the **REST Countries API** to fetch and display country information using plain HTML, CSS, and JavaScript. It contains three separate HTML pages for different types of queries:

---

## 1. Fetch by Country Name

**File:** `countryName.html`  

**Description:**  
Allows the user to search for a country by its **name** and display details like:
- Country name
- Capital
- Region / Continent
- Subregion
- Population
- Flag

**Usage:**  
1. Open the page in a browser.  
2. Enter the name of a country in the input box.  
3. Click the button to fetch and display information.  

---

## 2. Fetch by Capital Name

**File:** `capital.html`  

**Description:**  
Allows the user to search for a country by its **capital city**. The page displays:
- Country name
- Capital
- Region / Continent
- Subregion
- Population
- Flag

**Usage:**  
1. Open the page in a browser.  
2. Enter the capital city name in the input box.  
3. Click the button to fetch and display information.  

---

## 3. Fetch All Country Details

**File:** `AllCountryDetails.html`  

**Description:**  
Fetches the list of all countries and displays their details in **cards**:
- Country name
- Capital
- Region / Continent
- Subregion
- Population
- Flag

**Note:** The API requires specifying fields when fetching all countries. This page requests the following fields:  
`name, capital, region, subregion, population, flags`

**Usage:**  
1. Open the page in a browser.  
2. Click the button to fetch all country information.  
3. Scroll to see all countries displayed in separate cards.  

---

## API Used

- **REST Countries API v3**: [https://restcountries.com/](https://restcountries.com/)  
- Endpoints used:
  - `/v3.1/name/{name}`
  - `/v3.1/capital/{capital}`
  - `/v3.1/all?fields=name,capital,region,subregion,population,flags`

---

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- Fetch API for asynchronous API calls

---

## Project Structure

JavaScript_API_Fetching/
│
├── countryName.html # Search by country name
├── capital.html # Search by capital name
├── AllCountryDetails.html # Fetch all country details
└── README.md # Project documentation


---

## Author

- Gopala Krishnan S / Krishanzzz

---

## License

This project is open-source and free to use.
