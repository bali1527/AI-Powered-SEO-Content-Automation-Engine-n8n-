# 🔍 AI-Powered SEO Content Automation (n8n)

An end-to-end SEO automation workflow built with **n8n** that converts competitor analysis and keyword research into structured, LLM-ready content outlines.

---

## 🚀 Project Overview

This project automates SEO research by collecting SERP competitor data, scraping competitor websites for heading structures, enriching content with SEMrush keyword intelligence via Apify, and preparing structured inputs for AI-driven content generation.

---

## 🧠 Workflow Architecture

1. Fetches top SERP competitors using HTTP APIs  
2. Scrapes competitor websites to collect full HTML source  
3. Extracts H2 and H3 headings from competitor pages  
4. Retrieves secondary and related keywords using Apify (SEMrush actor)  
5. Merges SERP headings and keyword data into a unified structure  
6. Prepares LLM-ready input for automated content outline generation  
   *(LLM blog generation integration in progress)*

---

## 🛠 Tech Stack

- n8n (workflow automation)
- HTTP APIs (SERP & web scraping)
- Apify (SEMrush keyword research)
- JavaScript (n8n Code Node)
- LLMs (planned integration)

---

## ✨ Key Features

- Automated competitor analysis  
- SEO-focused web scraping  
- Semantic keyword enrichment  
- Structured, AI-ready content inputs  
- Scalable and modular n8n workflows  

---

## 🔮 Future Enhancements

- Full AI blog generation using LLM nodes  
- CMS publishing automation  
- Keyword clustering and intent analysis  
- Content gap and internal linking analysis  

---

## 📌 Use Cases

- AI-assisted blog creation  
- Programmatic SEO  
- Competitive SEO research  
- Content strategy automation  

---

## 👨‍💻 Author

Developed by an AI Engineer specializing in SEO automation and workflow orchestration using n8n.
