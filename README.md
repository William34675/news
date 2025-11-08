Your Group Name
saki
Member Details (name and student id)
tangshicheng 20232045
weipanye 20232100
anjiaqi 20232085

The URL of the Deployed Website
https://social-anti-fake-news-system.vercel.app/

Project Overview
Name: Social Anti-Fake News System
Nature: Crowd-sourced news-verification platform
Goal: Let users collaboratively decide news authenticity via voting & commenting, thus combat fake-news spread.
Key Features
1. Core User Operations
NewsInput – submit news you heard
News Browsing – view all submitted news
Voting – mark news as “Fake” or “Real”
Commenting – give reasoning for your judgment
2. News Verification Rules
Authenticity determined by vote count
Filter switches: “All News” | “Fake News” | “Real News”
System auto-updates news status once vote threshold reached
3. Page Features
Homepage
News list + filters
Customizable page size (5 / 10 / 20)
Each card shows: title, summary, status, publisher, publish-time
Pagination built-in
News Detail Page
Full content, title, status, publisher, publish-time
Event image support (HTML link format)
Entry to voting & comment reading
Voting Page
Binary choice: Fake News | Real News
Optional comment box for reasoning
Supporting image via URL link
Comments Page
Others’ vote results & comments
Pagination
Visual tendency indicator + full comment text
4. Data Storage
Local Storage (browser side) only
Data survives page refresh
No server-side persistence yet
5. Mock Data
Complete sample set included
Covers all status types
Demonstrates filtering & pagination
Technical Features
Responsive Design – desktop & mobile
Modern UI – gradient colors, card layout
User-Friendly Interaction – intuitive feedback
Data-Driven – status auto-decided by votes
Technology Stack
Frontend: HTML5 + CSS3 + JavaScript (ES6+)
Styling: Custom CSS with modern principles
Deployment: Vercel Platform
Data: Browser Local Storage
Installation & Running
Local Development
Clone
bash

git clone <repository-url>
cd social-anti-fake-news-system
Install deps
bash

npm install
Start dev server
bash

npm run dev
Visit http://localhost:3000 
Deploy to Vercel
Install CLI
bash

npm i -g vercel
Login
bash

vercel login
Deploy
bash

vercel
Access the URL returned by Vercel
Project Structure
social-anti-fake-news-system/
├─ index.html        # 主页面
├─ styles.css        # 样式
├─ script.js         # 业务逻辑
├─ package.json      # 项目配置
├─ vercel.json       # Vercel 部署配置
└─ README.md         # 项目文档
Contributing & License
Issues & Pull Requests welcome
License: MIT License
