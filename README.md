# 🌦️ WeatherAPI Power BI Dashboard

An interactive **Power BI dashboard** that visualizes **real-time weather and air quality data** using the [WeatherAPI](https://www.weatherapi.com/).  
This project demonstrates **API integration, data transformation in Power BI, and DAX-based custom measures** for live weather insights.  

---

## 🚀 Features
- 🌍 **Live Weather Data**: Real-time temperature, humidity, pressure, and wind speed.  
- 🌀 **Air Quality Index (AQI)**: Dynamic AQI status, color coding, and health suggestions using DAX.  
- 📊 **Interactive Visuals**: Cards, gauges, maps, and charts for different cities.  
- 🎨 **Custom Design**: Styled backgrounds and weather icons from the `resources` folder.  
- 🔄 **Template-Ready**: `.pbit` template allows reuse with any WeatherAPI key and city.  

---

## 🛠️ Tech Stack
- **Power BI Desktop** (data modeling & dashboarding)  
- **WeatherAPI** (JSON-based weather & AQI data)  
- **Power Query Editor** (for API response transformation)  
- **DAX** (for AQI calculations, formatting, and KPIs)  

---

## 📂 Project Structure
```
📁 WeatherAPI-PowerBI-Dashboard
 ┣ 📄 README.md              # Project documentation
 ┣ 📄 WeatherDashboard.pbit  # Power BI template file
 ┣ 📄 WeatherDashboard.pdf   # Exported PDF of dashboard
 ┣ 📄 Sample_Screenshot.png  # Sample Screenshot
 ┣ 📁 resources              # Design assets
 ┃ ┣ 📁 backgrounds          # Dashboard background images
 ┃ ┗ 📁 icons                # Weather icons
```

---

## ⚙️ Setup & Usage

1. **Clone this repository**
   ```bash
   git clone https://github.com/your-username/WeatherAPI-PowerBI-Dashboard.git
   ```

2. **Get a WeatherAPI Key**  
   - Sign up at [WeatherAPI](https://www.weatherapi.com/).  
   - Copy your API key.  

3. **Open the Power BI Template**  
   - Open `WeatherDashboard.pbit` in Power BI Desktop.  
   - Enter your **API key** and **default city** when prompted.  

4. **Customize Resources (Optional)**  
   - Replace images in `resources/backgrounds` for custom themes.  
   - Add or swap weather icons in `resources/icons`.  

5. **View Dashboard**  
   - Hit **Refresh** in Power BI to load live data.  
   - You can also preview the dashboard in the included `WeatherDashboard.pdf`.  

---

## 📸 Screenshots
![alt text](Sample_Screenshot.png)

---

## 📊 Example DAX Measure
```DAX
AQI Status = 
VAR AQI = ROUND(SELECTEDVALUE('Current'[current.air_quality.pm2_5]),0)
RETURN
SWITCH(
    TRUE(),
    AQI <= 50, "Good",
    AQI <= 100, "Moderate",
    AQI <= 150, "Unhealthy for Sensitive Groups",
    AQI <= 200, "Unhealthy",
    AQI <= 300, "Very Unhealthy",
    "Hazardous"
)
```

---

## 📌 Future Improvements
- Add **7-day forecast charts**.  
- Automate refresh with **Power BI Service Gateway**.  
- Add **historical weather analysis** with trends.  

---

## 🙌 Acknowledgements
- [WeatherAPI](https://www.weatherapi.com/) for weather & AQI data.  
- [The Developer Blog](https://thedeveloperyt.com/how-to-develop-a-power-bi-dashboard-with-weatherapi/) for tutorial guidance.  

---

## 📄 License
This project is licensed under the **MIT License** – free to use and modify with attribution.  
