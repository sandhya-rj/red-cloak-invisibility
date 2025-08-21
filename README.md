# 🧙 Invisible Cloak Project ✨

This project creates a magical invisibility cloak effect using OpenCV and Python.  
It works by capturing the background first and then replacing pixels of a chosen color (like red) with the background image,  
making it look like the object is invisible.  

---

## 🎥 Demo  

Here’s how the project looks in action:  

![Initial cloak effect](images/demo.png)  
![Another frame of invisibility effect](images/demo1.png)  

---

## ⚡ How it Works  

1. Capture the background for a few seconds at the start.  
2. Detect a specific color range (red by default).  
3. Replace those pixels with the background image.  
4. Combine the result to create the invisible cloak illusion.  

---

## 📦 Requirements  

- Python 3.x  
- OpenCV  
- Numpy  

Install the dependencies using:  

```bash
pip install -r requirements.txt