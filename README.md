# weather-application
my second project that me learn form Letsupdate
const API_KEY = "cc4d394eb4da1aaaf0b89d5efac8d960"
const BASE_URL = "https://api.openweathermap.org/data/2.5"

async function getweather(city) {
    const response = await fetch(
        `${BASE_UWL}/weather?q=${city}&appid=${API_KEY}&units=metric`
    );
    if (!responce.ok) throw new Error("city not found");
    return response.json();
}

//test it
getWeather("London").than(data => console.log(data));

function rendercurrentWeather(data) {
  const  current = document.getElementById("current");
  current.innerHTML = `
    <h2>${data.name}, ${data.sys.country}</h2>
    <div class="temp">${Math.round(data.main.temp)}°C</div>
    <div class="desc">${data.weather[0].description}</div>
    <div class="details">
      <span>Humidity: ${data.main.humidity}%</span>
      <span>Wind: ${data.wind.speed} m/s</span>
    </div>
  `;
}

document.getElementById("search-btn").addEventListener("click", async () => {
  const city = document.getElementById("city-input").value;
  if (!city) return;
  try {
    const data = await getWeather(city);
    renderCurrentWeather(data);
  } catch (err) {
    alert(err.message);
  }
});
