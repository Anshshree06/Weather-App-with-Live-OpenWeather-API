import requests

# OpenWeather API Key
API_KEY = "YOUR_API_KEY"

def get_weather():
    city = input("Enter city name: ")

    url = f"https://api.openweathermap.org/data/2.5/weather?q={city}&appid={API_KEY}&units=metric"

    response = requests.get(url)
    data = response.json()

    if response.status_code == 200:
        print("\n--- Weather Information ---")
        print("City:", data["name"])
        print("Temperature:", data["main"]["temp"], "°C")
        print("Weather:", data["weather"][0]["description"])
        print("Humidity:", data["main"]["humidity"], "%")
        print("Wind Speed:", data["wind"]["speed"], "m/s")

    else:
        print("City not found or API error!")

# Main Program
print("===== WEATHER APP =====")

while True:
    print("\n1. Check Weather")
    print("2. Exit")

    choice = input("Enter your choice: ")

    if choice == "1":
        get_weather()

    elif choice == "2":
        print("Thank you for using Weather App!")
        break

    else:
        print("Invalid choice! Try again.")
