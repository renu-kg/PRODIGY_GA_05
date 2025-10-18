# 🎨 Neural Style Transfer  

This project was created as part of my **Generative AI Internship at Prodigy InfoTech**.  
The goal was to blend the *content* of one image with the *style* of another — creating a brand-new AI-generated artwork.  

---

## 📋 Overview  

**Neural Style Transfer (NST)** is a deep-learning technique that uses a pre-trained convolutional neural network (like VGG19) to separate and recombine *content* and *style* from different images.  

- **Content Image →** provides the subject/structure (e.g., a dog photo)  
- **Style Image →** provides the artistic texture & color patterns (e.g., Kandinsky painting)  
- **Output →** merges both into a completely new art piece  

---

## ⚙️ How It Works  

1. **Load VGG19** (pre-trained on ImageNet) as a feature extractor  
2. **Extract features** from different layers — early layers for style, deeper layers for content  
3. **Compute three losses:**  
   - 🧩 Content Loss – preserves structure of the photo  
   - 🎨 Style Loss – captures patterns & textures of the artwork  
   - 🌈 Total Variation Loss – adds smoothness to the final image  
4. **Iteratively update** the image to minimize the total loss, balancing content & style  


---

## 🚀 Technologies Used  

```
🧠 TensorFlow 2  
🖼️ Keras VGG19 (pre-trained on ImageNet)  
🎨 Neural Style Transfer Algorithm  
📦 NumPy, Matplotlib, PIL  
```

---

## 📂 How to Run  

```
1️⃣ Clone this repository  
   git clone https://github.com/renu-kg/PRODIGY_GA_05.git  

2️⃣ Navigate to the folder  
   cd PRODIGY_GA_05  

3️⃣ Install dependencies  
   pip install tensorflow numpy matplotlib pillow  

4️⃣ Run the notebook or script  
   python neural_style_transfer.py  
   # or open in Google Colab for GPU speed  

5️⃣ Replace the content and style image URLs with your own to create custom artwork!  
```

---

## 💡 Key Learnings  

✨ How deep neural networks separate content & style  
🎨 Balancing content, style and variation loss for artistic results  
🧩 Using pre-trained models for creative AI tasks  
💻 Applying TensorFlow for computer vision and art generation  

---

## 💫 Internship Credit  

This project concludes my **Generative AI Internship at [Prodigy InfoTech](https://prodigyinfotech.dev)**.  
It beautifully showcases how AI can turn mathematics into art — merging logic and creativity into a single canvas. 💫  

---

## 📎 Connect With Me  

👩‍💻 **Renu K G**  
🌐 [GitHub](https://github.com/renu-kg)  

---

