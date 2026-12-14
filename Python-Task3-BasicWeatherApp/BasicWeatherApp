{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "840f9d14-82e6-46e4-8fda-5c4a0829e0a7",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "Requirement already satisfied: requests in .\\AppData\\Local\\Python\\pythoncore-3.15-64\\Lib\\site-packages (2.34.2)\n",
      "Requirement already satisfied: charset_normalizer<4,>=2 in .\\AppData\\Local\\Python\\pythoncore-3.15-64\\Lib\\site-packages (from requests) (3.5.3)\n",
      "Requirement already satisfied: idna<4,>=2.5 in .\\AppData\\Local\\Python\\pythoncore-3.15-64\\Lib\\site-packages (from requests) (3.20)\n",
      "Requirement already satisfied: urllib3<3,>=1.26 in .\\AppData\\Local\\Python\\pythoncore-3.15-64\\Lib\\site-packages (from requests) (2.8.0)\n",
      "Requirement already satisfied: certifi>=2023.5.7 in .\\AppData\\Local\\Python\\pythoncore-3.15-64\\Lib\\site-packages (from requests) (2026.11.20)\n"
     ]
    },
    {
     "name": "stderr",
     "output_type": "stream",
     "text": [
      "\n",
      "[notice] A new release of pip is available: 26.2.2 -> 26.3\n",
      "[notice] To update, run: C:\\Users\\DELL\\AppData\\Local\\Python\\pythoncore-3.15-64\\python.exe -m pip install --upgrade pip\n"
     ]
    }
   ],
   "source": [
    "!pip install requests\n"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 6,
   "id": "0a169db6-e8ae-4b80-b31f-62da6b465d0a",
   "metadata": {},
   "outputs": [
    {
     "name": "stdin",
     "output_type": "stream",
     "text": [
      "Enter your OpenWeatherMap API Key:  ········\n",
      "Enter city name:  Delhi\n"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\n",
      "----- WEATHER REPORT -----\n",
      "City: Delhi\n",
      "Temperature: 17.96 °C\n",
      "Weather: mist\n",
      "Humidity: 88 %\n",
      "Wind Speed: 1.03 m/s\n"
     ]
    }
   ],
   "source": [
    "import requests\n",
    "from getpass import getpass\n",
    "\n",
    "# Enter your API key securely\n",
    "API_KEY = getpass(\"Enter your OpenWeatherMap API Key: \")\n",
    "\n",
    "# Enter city name\n",
    "city = input(\"Enter city name: \")\n",
    "\n",
    "# API URL\n",
    "url = \"https://api.openweathermap.org/data/2.5/weather\"\n",
    "\n",
    "# Request parameters\n",
    "params = {\n",
    "    \"q\": city,\n",
    "    \"appid\": API_KEY,\n",
    "    \"units\": \"metric\"\n",
    "}\n",
    "\n",
    "# Fetch weather data\n",
    "response = requests.get(url, params=params)\n",
    "\n",
    "if response.status_code == 200:\n",
    "    data = response.json()\n",
    "\n",
    "    print(\"\\n----- WEATHER REPORT -----\")\n",
    "    print(\"City:\", data[\"name\"])\n",
    "    print(\"Temperature:\", data[\"main\"][\"temp\"], \"°C\")\n",
    "    print(\"Weather:\", data[\"weather\"][0][\"description\"])\n",
    "    print(\"Humidity:\", data[\"main\"][\"humidity\"], \"%\")\n",
    "    print(\"Wind Speed:\", data[\"wind\"][\"speed\"], \"m/s\")\n",
    "\n",
    "else:\n",
    "    print(\"Error:\", response.json().get(\"message\", \"Unable to fetch weather\"))\n",
    "    "
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "b52a5075-9998-4f8c-b665-1105d01d3fe9",
   "metadata": {},
   "outputs": [],
   "source": [
    "import tkinter as tk\n",
    "from tkinter import messagebox\n",
    "import requests\n",
    "\n",
    "API_KEY = \"74a82e39df193a063d0e6ea78fed51f7\"\n",
    "\n",
    "def get_weather():\n",
    "    city = city_entry.get().strip()\n",
    "\n",
    "    if not city:\n",
    "        messagebox.showerror(\"Error\", \"Enter a city name!\")\n",
    "        return\n",
    "\n",
    "    url = \"https://api.openweathermap.org/data/2.5/weather\"\n",
    "    params = {\"q\": city, \"appid\": API_KEY, \"units\": \"metric\"}\n",
    "\n",
    "    try:\n",
    "        response = requests.get(url, params=params, timeout=10)\n",
    "        data = response.json()\n",
    "\n",
    "        if response.status_code == 200:\n",
    "            city_label.config(text=data[\"name\"])\n",
    "            temp_label.config(text=f\"{data['main']['temp']}°C\")\n",
    "            weather_label.config(\n",
    "                text=data[\"weather\"][0][\"description\"].title()\n",
    "            )\n",
    "            humidity_label.config(\n",
    "                text=f\"Humidity: {data['main']['humidity']}%\"\n",
    "            )\n",
    "            wind_label.config(\n",
    "                text=f\"Wind Speed: {data['wind']['speed']} m/s\"\n",
    "            )\n",
    "        else:\n",
    "            messagebox.showerror(\"Error\", data.get(\"message\", \"City not found\"))\n",
    "\n",
    "    except requests.exceptions.RequestException:\n",
    "        messagebox.showerror(\"Error\", \"Check your internet connection!\")\n",
    "\n",
    "root = tk.Tk()\n",
    "root.title(\"Weather App\")\n",
    "root.geometry(\"450x500\")\n",
    "root.configure(bg=\"#1B2631\")\n",
    "\n",
    "tk.Label(root, text=\"WEATHER APP\",\n",
    "         font=(\"Arial\", 24, \"bold\"),\n",
    "         fg=\"white\", bg=\"#1B2631\").pack(pady=25)\n",
    "\n",
    "city_entry = tk.Entry(root, font=(\"Arial\", 14), justify=\"center\")\n",
    "city_entry.pack(pady=10)\n",
    "city_entry.insert(0, \"Delhi\")\n",
    "\n",
    "tk.Button(root, text=\"Get Weather\",\n",
    "          font=(\"Arial\", 12, \"bold\"),\n",
    "          bg=\"#3498DB\", fg=\"white\",\n",
    "          command=get_weather).pack(pady=15)\n",
    "\n",
    "city_label = tk.Label(root, text=\"City\",\n",
    "                      font=(\"Arial\", 20, \"bold\"),\n",
    "                      fg=\"white\", bg=\"#1B2631\")\n",
    "city_label.pack(pady=10)\n",
    "\n",
    "temp_label = tk.Label(root, text=\"--°C\",\n",
    "                      font=(\"Arial\", 35, \"bold\"),\n",
    "                      fg=\"#F4D03F\", bg=\"#1B2631\")\n",
    "temp_label.pack(pady=5)\n",
    "\n",
    "weather_label = tk.Label(root, text=\"Weather condition\",\n",
    "                         font=(\"Arial\", 14),\n",
    "                         fg=\"white\", bg=\"#1B2631\")\n",
    "weather_label.pack(pady=10)\n",
    "\n",
    "humidity_label = tk.Label(root, text=\"Humidity: --\",\n",
    "                          font=(\"Arial\", 12),\n",
    "                          fg=\"white\", bg=\"#1B2631\")\n",
    "humidity_label.pack(pady=8)\n",
    "\n",
    "wind_label = tk.Label(root, text=\"Wind Speed: --\",\n",
    "                      font=(\"Arial\", 12),\n",
    "                      fg=\"white\", bg=\"#1B2631\")\n",
    "wind_label.pack(pady=8)\n",
    "\n",
    "root.mainloop()"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "0e3b7fe8-28b5-428a-ab4c-f07b7b267613",
   "metadata": {},
   "outputs": [],
   "source": []
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "3be4ce1e-9c00-4736-85b7-aded9344d766",
   "metadata": {},
   "outputs": [],
   "source": []
  }
 ],
 "metadata": {
  "kernelspec": {
   "display_name": "Python 3 (ipykernel)",
   "language": "python",
   "name": "python3"
  },
  "language_info": {
   "codemirror_mode": {
    "name": "ipython",
    "version": 3
   },
   "file_extension": ".py",
   "mimetype": "text/x-python",
   "name": "python",
   "nbconvert_exporter": "python",
   "pygments_lexer": "ipython3",
   "version": "3.15.2"
  }
 },
 "nbformat": 4,
 "nbformat_minor": 5
}
