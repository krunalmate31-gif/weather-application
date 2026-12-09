const API_KEY = "cc4d394eb4da1aaaf0b89d5efac8d960";
const BASE_URL = "https://api.openweathermap.org/data/2.5";

async function getWeather(city) {
    const response = await fetch(
        `${BASE_URL}/weather?q=${encodeURIComponent(city)}&appid=${API_KEY}&units=metric`
    );
    if (!response.ok) throw new Error("City not found");
    return response.json();
}

const cityInput = document.getElementById("cityInput");
const searchBtn = document.getElementById("searchBtn");
const result = document.getElementById("result");

function showWeather(data) {
    result.innerHTML = `
        <h2>${data.name}, ${data.sys.country}</h2>
        <p>Temperature: ${data.main.temp} °C</p>
        <p>Condition: ${data.weather[0].description}</p>
        <p>Humidity: ${data.main.humidity}%</p>
        <p>Wind: ${data.wind.speed} m/s</p>
    `;
}

async function handleSearch() {
    const city = cityInput.value.trim();
    if (!city) {
        result.textContent = "Please enter a city name.";
        return;
    }
    result.textContent = "Loading...";
    try {
        const data = await getWeather(city);
        console.log(data);
        showWeather(data);
    } catch (error) {
        result.textContent = error.message;
    }
}

searchBtn.addEventListener("click", handleSearch);
cityInput.addEventListener("keydown", (e) => {
    if (e.key === "Enter") handleSearch();
});
