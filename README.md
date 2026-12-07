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
