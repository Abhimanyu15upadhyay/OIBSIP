{
 "cells": [
  {
   "cell_type": "code",
   "execution_count": 1,
   "id": "070aa709-693b-4707-b75e-5017f6e41691",
   "metadata": {},
   "outputs": [
    {
     "name": "stdin",
     "output_type": "stream",
     "text": [
      "Enter your name:  Abhimanyu \n",
      "Enter your weight in kg:  66\n",
      "Enter your height in meters:  1.75\n"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\n",
      "----- BMI REPORT -----\n",
      "Name: Abhimanyu \n",
      "Your BMI is: 21.55\n",
      "Category: Normal weight\n"
     ]
    }
   ],
   "source": [
    "# BMI Calculator\n",
    "\n",
    "name = input(\"Enter your name: \")\n",
    "\n",
    "weight = float(input(\"Enter your weight in kg: \"))\n",
    "\n",
    "height = float(input(\"Enter your height in meters: \"))\n",
    "\n",
    "# Calculate BMI\n",
    "bmi = weight / (height ** 2)\n",
    "\n",
    "print(\"\\n----- BMI REPORT -----\")\n",
    "print(\"Name:\", name)\n",
    "print(\"Your BMI is:\", round(bmi, 2))\n",
    "\n",
    "# Check BMI category\n",
    "if bmi < 18.5:\n",
    "    print(\"Category: Underweight\")\n",
    "elif bmi < 25:\n",
    "    print(\"Category: Normal weight\")\n",
    "elif bmi < 30:\n",
    "    print(\"Category: Overweight\")\n",
    "else:\n",
    "    print(\"Category: Obese\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 2,
   "id": "846ade3f-c4ff-47f0-a9fe-68a931e8d3fb",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "===== BMI CALCULATOR =====\n"
     ]
    },
    {
     "name": "stdin",
     "output_type": "stream",
     "text": [
      "Enter your name:  Abhimanyu \n",
      "Enter your weight (kg):  66\n",
      "Enter your height (meters):  1.75\n"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\n",
      "----- BMI REPORT -----\n",
      "Name: Abhimanyu \n",
      "Your BMI is: 21.55\n",
      "Category: Normal weight\n"
     ]
    }
   ],
   "source": [
    "print(\"===== BMI CALCULATOR =====\")\n",
    "\n",
    "name = input(\"Enter your name: \")\n",
    "\n",
    "try:\n",
    "    weight = float(input(\"Enter your weight (kg): \"))\n",
    "    height = float(input(\"Enter your height (meters): \"))\n",
    "\n",
    "    if weight <= 0 or height <= 0:\n",
    "        print(\"Error: Weight and height must be positive!\")\n",
    "    else:\n",
    "        bmi = weight / (height ** 2)\n",
    "\n",
    "        print(\"\\n----- BMI REPORT -----\")\n",
    "        print(\"Name:\", name)\n",
    "        print(\"Your BMI is:\", round(bmi, 2))\n",
    "\n",
    "        if bmi < 18.5:\n",
    "            print(\"Category: Underweight\")\n",
    "        elif bmi < 25:\n",
    "            print(\"Category: Normal weight\")\n",
    "        elif bmi < 30:\n",
    "            print(\"Category: Overweight\")\n",
    "        else:\n",
    "            print(\"Category: Obese\")\n",
    "\n",
    "except ValueError:\n",
    "    print(\"Error: Please enter valid numeric values!\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 3,
   "id": "a34c1da2-5883-46c4-861d-09ed5d1904b1",
   "metadata": {},
   "outputs": [
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "===== BMI CALCULATOR =====\n"
     ]
    },
    {
     "name": "stdin",
     "output_type": "stream",
     "text": [
      "Enter your name:  Rahul\n",
      "Enter your weight (kg):  80\n",
      "Enter your height (meters):  1.75\n"
     ]
    },
    {
     "name": "stdout",
     "output_type": "stream",
     "text": [
      "\n",
      "----- BMI REPORT -----\n",
      "Name: Rahul\n",
      "BMI: 26.12\n",
      "Category: Overweight\n",
      "Suggestion: Focus on healthy eating and physical activity.\n"
     ]
    }
   ],
   "source": [
    "print(\"===== BMI CALCULATOR =====\")\n",
    "\n",
    "name = input(\"Enter your name: \")\n",
    "\n",
    "try:\n",
    "    weight = float(input(\"Enter your weight (kg): \"))\n",
    "    height = float(input(\"Enter your height (meters): \"))\n",
    "\n",
    "    if weight <= 0 or height <= 0:\n",
    "        print(\"Please enter positive values.\")\n",
    "\n",
    "    else:\n",
    "        bmi = weight / (height ** 2)\n",
    "\n",
    "        print(\"\\n----- BMI REPORT -----\")\n",
    "        print(\"Name:\", name)\n",
    "        print(\"BMI:\", round(bmi, 2))\n",
    "\n",
    "        if bmi < 18.5:\n",
    "            print(\"Category: Underweight\")\n",
    "            print(\"Suggestion: Focus on balanced nutrition.\")\n",
    "\n",
    "        elif bmi < 25:\n",
    "            print(\"Category: Normal weight\")\n",
    "            print(\"Suggestion: Maintain a balanced diet and regular exercise.\")\n",
    "\n",
    "        elif bmi < 30:\n",
    "            print(\"Category: Overweight\")\n",
    "            print(\"Suggestion: Focus on healthy eating and physical activity.\")\n",
    "\n",
    "        else:\n",
    "            print(\"Category: Obese\")\n",
    "            print(\"Suggestion: Consider consulting a healthcare professional.\")\n",
    "\n",
    "except ValueError:\n",
    "    print(\"Please enter valid numbers.\")"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": 5,
   "id": "7e5b5849-d75a-45fa-ad49-ccf29d795dd7",
   "metadata": {},
   "outputs": [],
   "source": [
    "import tkinter as tk\n",
    "from tkinter import messagebox\n",
    "\n",
    "def calculate_bmi():\n",
    "    try:\n",
    "        weight = float(weight_entry.get())\n",
    "        height = float(height_entry.get())\n",
    "\n",
    "        if weight <= 0 or height <= 0:\n",
    "            messagebox.showerror(\"Error\", \"Enter positive values!\")\n",
    "            return\n",
    "\n",
    "        bmi = weight / (height ** 2)\n",
    "\n",
    "        if bmi < 18.5:\n",
    "            category = \"Underweight\"\n",
    "        elif bmi < 25:\n",
    "            category = \"Normal Weight\"\n",
    "        elif bmi < 30:\n",
    "            category = \"Overweight\"\n",
    "        else:\n",
    "            category = \"Obese\"\n",
    "\n",
    "        result_label.config(\n",
    "            text=f\"Your BMI: {bmi:.2f}\\nCategory: {category}\"\n",
    "        )\n",
    "\n",
    "    except ValueError:\n",
    "        messagebox.showerror(\"Error\", \"Please enter valid numbers!\")\n",
    "\n",
    "# Create window\n",
    "root = tk.Tk()\n",
    "root.title(\"BMI Calculator\")\n",
    "root.geometry(\"400x350\")\n",
    "root.configure(bg=\"#EAF2F8\")\n",
    "\n",
    "# Heading\n",
    "title = tk.Label(\n",
    "    root, text=\"BMI CALCULATOR\",\n",
    "    font=(\"Arial\", 20, \"bold\"),\n",
    "    bg=\"#EAF2F8\"\n",
    ")\n",
    "title.pack(pady=20)\n",
    "\n",
    "# Weight input\n",
    "tk.Label(root, text=\"Weight (kg)\", bg=\"#EAF2F8\").pack()\n",
    "weight_entry = tk.Entry(root)\n",
    "weight_entry.pack(pady=5)\n",
    "\n",
    "# Height input\n",
    "tk.Label(root, text=\"Height (meters)\", bg=\"#EAF2F8\").pack()\n",
    "height_entry = tk.Entry(root)\n",
    "height_entry.pack(pady=5)\n",
    "\n",
    "# Calculate button\n",
    "tk.Button(\n",
    "    root, text=\"Calculate BMI\",\n",
    "    command=calculate_bmi,\n",
    "    bg=\"#2874A6\", fg=\"white\"\n",
    ").pack(pady=15)\n",
    "\n",
    "# Result\n",
    "result_label = tk.Label(\n",
    "    root, text=\"Enter your details\",\n",
    "    font=(\"Arial\", 12),\n",
    "    bg=\"#EAF2F8\"\n",
    ")\n",
    "result_label.pack(pady=10)\n",
    "\n",
    "root.mainloop()"
   ]
  },
  {
   "cell_type": "code",
   "execution_count": null,
   "id": "0512414e-ec8b-4394-b940-7bab4da85ffe",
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
