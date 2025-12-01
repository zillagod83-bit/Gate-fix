# MCQ Practice App - Production Ready

## ✅ Latest OCR Fix Applied

**Simplified Gemini prompt** - Better extraction of MCQ from book page photos.

## 🚀 Quick Start

### 1. Install & Test Locally
```bash
npm install
npm run dev
```

Open http://localhost:5000

### 2. Test OCR
- Go to OCR page
- Take clear photo of book MCQ page
- Upload and test

### 3. Deploy to Vercel
```bash
git init
git remote add origin https://github.com/YOUR-USERNAME/MCQ-web-scan.git
git add .
git commit -m "Deploy MCQ app to Vercel"
git branch -M main
git push -u origin main
```

Go to vercel.com, import repo, and auto-deploy!

## 🎯 What's Fixed

✅ Simplified OCR prompt - Gemini responds faster & better
✅ Cleaner error messages with debugging info
✅ All imports fixed for TypeScript
✅ Vercel config ready
✅ Database schema included

## 📋 Features

- CSV/Excel import for MCQs
- OCR scanning with Google Gemini
- AI explanations (OpenAI + Gemini)
- Cloud sync for topics
- Mobile responsive design
- Offline-first approach

## 🔑 Environment Variables (Vercel)

Add in Vercel Project Settings:
- `GEMINI_API_KEY` = Your Gemini API key

## 💡 If OCR Still Not Working

1. Ensure image is **clear and well-lit**
2. Text should be **dark on light background**
3. All 4 options **clearly visible**
4. Photo should be **straight (not tilted)**

## ✨ You're All Set!

Ready to deploy to Vercel. Good luck! 🚀
