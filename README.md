# ZARVAN GROUP CRM (iPhone PWA)

یک اپ سبک مدیریت فروش (CRM) به‌صورت PWA برای آیفون، به فارسی (راست‌به‌چپ).

A lightweight, offline-capable sales CRM as a Progressive Web App (iPhone-friendly, Persian RTL UI).

## امکانات / Features

- ثبت شرکت، مسئول خرید، شماره واتساپ، ولایت، محصول، وضعیت مذاکره، تعداد، قیمت، یادداشت و تاریخ پیگیری
- پیام‌های آماده (HIBA و DABDUB) و باز کردن چت از طریق `wa.me` (ارسال نهایی دستی است)
- جستجو، ویرایش، خروجی CSV و پشتیبان JSON
- کار آفلاین با Service Worker

## نصب / Install

1. فایل‌ها را روی یک هاست **HTTPS** آپلود کنید (مثلاً GitHub Pages).
2. آدرس را در Safari باز کنید.
3. Share ← **Add to Home Screen**.

### انتشار با GitHub Pages

Settings ← Pages ← Source: `Deploy from a branch` ← Branch: `main` / `(root)` ← Save.

## حریم خصوصی / Privacy

همه داده‌ها فقط در `localStorage` مرورگر همان دستگاه ذخیره می‌شوند و جایی ارسال نمی‌شوند. مرتب از JSON پشتیبان بگیرید.
Everything is stored locally in the browser (`localStorage`). Nothing is sent to a server.

## ساختار / Structure

```
index.html
manifest.webmanifest
sw.js
icons/icon-192.png
icons/icon-512.png
```
