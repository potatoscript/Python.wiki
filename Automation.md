# **🤖 Automation with Python – A Complete Guide 🚀**  

Python is a powerful tool for **automating repetitive tasks**, saving time, and increasing productivity. From handling files to sending emails, Python can automate almost anything!  

---

## **📌 1. Installing Required Libraries**  

Before starting, install the necessary libraries:  

```sh
pip install pyautogui selenium openpyxl requests beautifulsoup4
```
✅ **Now you're ready to automate tasks!** 🚀  

---

## **📌 2. Automating Keyboard & Mouse Actions** (Using `pyautogui`)  

### **✅ Step 1: Install & Import PyAutoGUI**  
```python
import pyautogui  
import time  

time.sleep(3)  # Wait for 3 seconds before starting
print(pyautogui.position())  # Get current mouse position
```
✔ **Use this to find coordinates for automation.**  

### **✅ Step 2: Move Mouse & Click**  
```python
pyautogui.moveTo(500, 500, duration=1)  # Move to (x=500, y=500) in 1 sec
pyautogui.click()  # Click at the current position
```

### **✅ Step 3: Type Automatically**  
```python
pyautogui.write("Hello, World!", interval=0.1)  # Type with delay
pyautogui.press("enter")  # Press the Enter key
```
✔ **This is useful for auto-filling forms.**  

---

## **📌 3. Automating Web Tasks** (Using `Selenium`)  

### **✅ Step 1: Install Selenium & Download WebDriver**  
1. Install Selenium:  
   ```sh
   pip install selenium
   ```
2. Download Chrome WebDriver from [chromedriver.chromium.org](https://chromedriver.chromium.org/) and place it in your project folder.

### **✅ Step 2: Open a Website & Search on Google**  
```python
from selenium import webdriver  
from selenium.webdriver.common.keys import Keys  

driver = webdriver.Chrome()  
driver.get("https://www.google.com")  

search_box = driver.find_element("name", "q")  
search_box.send_keys("Python automation")  
search_box.send_keys(Keys.RETURN)  # Press Enter
```
✔ **This automates web browsing tasks!**  

---

## **📌 4. Automating Emails** (Using `smtplib`)  

### **✅ Step 1: Send an Email Using Gmail**  
```python
import smtplib  

sender_email = "your_email@gmail.com"  
receiver_email = "recipient@gmail.com"  
password = "your_app_password"  

message = "Subject: Automated Email\n\nHello! This email was sent using Python!"  

with smtplib.SMTP("smtp.gmail.com", 587) as server:  
    server.starttls()  
    server.login(sender_email, password)  
    server.sendmail(sender_email, receiver_email, message)  
```
✔ **Remember to enable "Less secure apps" in Gmail settings or use App Passwords!**  

---

## **📌 5. Automating Excel Files** (Using `openpyxl`)  

### **✅ Step 1: Create & Write to an Excel File**  
```python
import openpyxl  

wb = openpyxl.Workbook()  
sheet = wb.active  
sheet["A1"] = "Name"  
sheet["B1"] = "Age"  
sheet.append(["Alice", 25])  
wb.save("data.xlsx")  
```
✔ **Great for automating report generation!**  

---

## **📌 6. Automating Web Scraping** (Using `BeautifulSoup`)  

### **✅ Step 1: Extract Data from a Website**  
```python
import requests  
from bs4 import BeautifulSoup  

url = "https://example.com"  
response = requests.get(url)  
soup = BeautifulSoup(response.text, "html.parser")  

print(soup.title.text)  # Get the page title
```
✔ **Useful for extracting stock prices, news, etc.**  

---

## **📌 7. Automating File Management**  

### **✅ Step 1: Organizing Files by Type**  
```python
import os  
import shutil  

source_folder = "C:/Users/YourName/Downloads"  
dest_folder = "C:/Users/YourName/Documents/Sorted_Files"  

for file in os.listdir(source_folder):  
    if file.endswith(".pdf"):  
        shutil.move(os.path.join(source_folder, file), os.path.join(dest_folder, "PDFs"))  
    elif file.endswith(".jpg") or file.endswith(".png"):  
        shutil.move(os.path.join(source_folder, file), os.path.join(dest_folder, "Images"))  
```
✔ **Automatically moves files to folders based on type!**  

---

## **📌 8. Scheduling Automated Tasks** (Using `schedule`)  

### **✅ Step 1: Run a Script Every Day at 9 AM**  
```python
import schedule  
import time  

def job():  
    print("Running scheduled task!")  

schedule.every().day.at("09:00").do(job)  

while True:  
    schedule.run_pending()  
    time.sleep(1)  
```
✔ **Run scripts automatically at a specific time!**  
