# Market Research

In-depth analysis of the current event and task management market to identify the unique positioning of **EventFlow**.

---

## 1. Similar Products Research
We have analyzed 5 leading products that offer features related to event organization, task management, or mapping:

* **Whova:** A top-tier all-in-one event management app. It provides attendees with schedules and maps, but its custom floor plan feature is often a static PDF or part of an expensive enterprise package.
* **Eventbrite:** The industry standard for ticketing and basic event info. While great for reach, it lacks any internal task coordination or spatial mapping for the organizing team.
* **Trello:** Excellent for task management using "Cards" and "Boards." However, it has zero native spatial awareness; you know *what* to do, but never *where* it is on a physical layout.
* **Map D (by Nextech AR):** Specialized in interactive floor plans for trade shows. It allows uploading an image and placing "booths," which is very similar to our map feature, but it is too complex and expensive for small organizations.
* **MAPOG:** A GIS-based tool that allows assigning tasks on a map. However, it relies heavily on GPS coordinates and real-world maps rather than custom-uploaded images (indoor floor plans).

---

## 2. Comparison Table

| Feature | EventFlow | Whova | Eventbrite | Trello | Map D |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Task Assignment** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes | ❌ No |
| **Custom Image Map** | ✅ Yes | ⚠️ Limited | ❌ No | ❌ No | ✅ Yes |
| **Role-based (BTC/Member)** | ✅ Yes | ✅ Yes | ❌ No | ⚠️ Basic | ✅ Yes |
| **Reminders (5m before)** | ✅ Yes | ✅ Yes | ❌ No | ✅ Yes | ❌ No |
| **Affordability for Clubs** | ✅ High | ❌ Low | ✅ High | ✅ High | ❌ Low |

---

## 3. Gaps and Opportunities

### 💡 The "Spatial Gap" in Task Management
Most general task apps (Trello, Asana) treat location as a text field (e.g., "Hall A"). **EventFlow** identifies that in large-scale events, "Hall A" is not specific enough. By allowing BTC to pin tasks on a custom floor plan image, we eliminate confusion and reduce the time spent searching for locations.

### 💡 GPS Inaccuracy vs. Custom Maps
Standard map apps (Google Maps) fail indoors or in specific venues where GPS signal is weak or the layout is unique (like a temporary festival site). **EventFlow** uses a coordinate system based on an **uploaded image**, ensuring 100% accuracy regardless of GPS availability.

### 💡 Opportunity for Small-to-Mid Size Groups
Professional tools like *Whova* or *Map D* are designed for multi-million dollar conferences. There is a massive opportunity for a lightweight, React Native-based solution like **EventFlow** to serve student clubs (like **BKFC**), local organizers, and university events that need professional coordination without the enterprise price tag.

---