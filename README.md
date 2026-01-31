# MiniGameAndMiniAppWithGD
learn gd engine
# 🚀 Godot Engine Learning Roadmap: 10 Mini-Projects

คู่มือรวมไอเดียโปรเจกต์ขนาดเล็กสำหรับฝึกฝน Godot Engine (เน้น GDScript ที่มี Syntax คล้าย Python) เพื่อสร้างทักษะการพัฒนาเกมและแอปพลิเคชัน

---

## 🎮 1. 2D Platformer (Starter)
**Focus:** `CharacterBody2D`, Gravity, Sprite Animation.
* **Pros:** เห็นผลลัพธ์การเคลื่อนที่เร็ว, เข้าใจหลักการ Vector2 พื้นฐาน
* **Cons:** การปรับจูน "ความรู้สึก" ของการกระโดด (Game Feel) ค่อนข้างใช้เวลา

## ⚔️ 2. Top-down Survivor
**Focus:** Enemy Spawning, Timers, Signal System.
* **Pros:** ฝึกการจัดการ Object จำนวนมาก และการใช้ Global Event Bus
* **Cons:** โครงสร้าง Code อาจยุ่งเหยิงได้ง่ายหากไม่แบ่ง Layer ให้ดี

## 🃏 3. Memory Card Match
**Focus:** UI Nodes (TextureButton), GridContainer, Logic State.
* **Pros:** ฝึกการใช้ UI System ของ Godot อย่างเต็มที่
* **Cons:** ไม่ค่อยได้แตะส่วนของ Physics หรือ Game Loop

## ☁️ 4. Weather Dashboard (MiniApp)
**Focus:** `HTTPRequest`, JSON Parsing, REST API.
* **Pros:** ใช้ทักษะเดิมจาก **Python/Node.js** ได้ทันทีในการจัดการ Data
* **Cons:** ต้องรับมือกับ Network Latency และ Error Handling

## 🏰 5. Procedural Dungeon Generator
**Focus:** Algorithms (DFS/BFS), TileMap manipulation.
* **Pros:** พัฒนาทักษะ Logical Thinking และการจัดการ Arrays/Dictionaries
* **Cons:** ยากที่จะสุ่มออกมาให้ดูสวยงามและเล่นได้จริงในตอนแรก

---



---

## 🎯 6. Physics-based Puzzle
**Focus:** `RigidBody2D`, Mouse Input (Impulse), Collision Layers.
* **Pros:** เข้าใจความสัมพันธ์ระหว่างแรง มวล และแรงเสียดทาน
* **Cons:** ฟิสิกส์อาจแสดงผลเพี้ยน (Jitter) หากวาง Object ซ้อนกันมากเกินไป

## 🏎️ 7. Local Multiplayer Racing
**Focus:** Multi-Input Mapping, Viewport Split, Camera Follow.
* **Pros:** เรียนรู้วิธีจัดการ Input สำหรับผู้เล่นหลายคนในเครื่องเดียว
* **Cons:** ต้องมี Gamepad หรือคีย์บอร์ดที่รองรับการกดพร้อมกันหลายปุ่ม

## 🌲 8. 3D First-Person Explorer
**Focus:** `Node3D`, Camera3D, Mouse Capture, Environment Lighting.
* **Pros:** เป็นประตูสู่การทำเกม 3D และเข้าใจ Spatial Coordinate
* **Cons:** การจัดระเบียบ 3D Assets และการคำนวณ 3D Vector ยากกว่า 2D

## 💰 9. Clicker/Idle Game
**Focus:** Data Persistence (`ConfigFile`), Save/Load Logic.
* **Pros:** ฝึกการเก็บข้อมูลเกม (Save Game) และการทำ UI Animation
* **Cons:** ความน่าสนใจของเกมขึ้นอยู่กับการคำนวณตัวเลข (Balance) เป็นหลัก

## 🎒 10. Inventory System
**Focus:** `Resources`, Custom Classes, Drag & Drop UI.
* **Pros:** สร้างระบบที่นำไป Re-use ได้ในแทบทุกโปรเจกต์ในอนาคต
* **Cons:** ต้องวางแผน Data Structure ให้ยืดหยุ่น ซึ่งอาจซับซ้อนสำหรับมือใหม่

---

## 📊 Summary Table

| Project | Focus Skill | Difficulty |
| :--- | :--- | :--- |
| **Platformer** | Physics & Movement | ⭐ |
| **Weather App** | API & JSON | ⭐⭐ |
| **Dungeon Gen** | Algorithm | ⭐⭐⭐ |
| **Inventory** | Data Management | ⭐⭐ |

---
