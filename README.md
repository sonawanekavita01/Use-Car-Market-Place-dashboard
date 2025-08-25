**🚗 Used-Car Marketplace Dashboard**

An interactive desktop dashboard for exploring, analyzing, and visualizing used car datasets. Built with Python, Tkinter,
ttkbootstrap, and Matplotlib. Perfect for car enthusiasts, data analysts, and anyone who wants insights into the used-car market!

🌟 Features

Interactive Filters
Filter cars by Make, Drivetrain, Price range, and Year range.

Overview Tab

📊 Price Distribution Histogram

🚘 Mileage vs Price Scatter Plot (clickable for details)

🥧 Cars by Drivetrain Pie Chart

📈 Top 10 Makes by Average Price

Analysis Tab

🔥 Correlation Heatmap of numeric features

💵 Price Distribution by Make

⛽ City MPG vs Highway MPG Scatter Plot

⭐ Ratings Analysis (consumer, comfort, performance, reliability, and more)

Data Tab

Searchable data table

Export filtered results to CSV

Dashboard Cards
Quick summary of:

Total Cars

Average Price

Average Mileage

Average Rating

🛠 Installation

Clone the repository:

git clone <repository-url>
cd used-car-dashboard


Install required dependencies:

pip install ttkbootstrap matplotlib pandas numpy


Make sure your dataset cars_raw.csv is in the project folder.

Run the dashboard:

python used_car_dashboard.py

📂 Data Requirements

CSV file named cars_raw.csv

Required columns:

make (car brand)

price (numeric price)

Optional columns:

model, year, mileage, drivetrain, minmpg, maxmpg, ratings columns (consumer, comfort, reliability, performance, etc.)

The dashboard automatically handles column aliases and missing data.

🎨 Screenshots

<img width="1919" height="1013" alt="Screenshot 2025-08-25 130422" src="https://github.com/user-attachments/assets/a1416ede-d266-44e2-86f4-3a64ed3526c3" />


<img width="1918" height="1013" alt="Screenshot 2025-08-25 130445" src="https://github.com/user-attachments/assets/7e0afe0a-e4e1-47f5-82e7-53e3f5f1fd8d" />

<img width="1920" height="1080" alt="Screenshot (365)" src="https://github.com/user-attachments/assets/ddebd039-82c0-457f-b537-aca09c806620" />



⚡ Notes

The dashboard supports click-to-annotate scatter plots.

Limits data table to 500 rows for performance.

Dark-themed UI with modern, responsive design via ttkbootstrap.

Ideal for interactive data exploration and quick insights.

💻 Tech Stack

Python 3.13+

Tkinter & ttkbootstrap (GUI)

Matplotlib (plots & charts)

Pandas / NumPy (data handling)

📈 Future Improvements

Export plots as images

Interactive charts using Plotly or Bokeh

Additional filters (fuel type, transmission, etc.)

Dashboard packaging into an executable (.exe) for non-Python users

🔗 License

MIT License – free to use and modify.
