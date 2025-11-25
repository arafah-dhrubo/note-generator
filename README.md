# 📝 Scrum Note Generator

A **web-based tool** to quickly generate Scrum notes for daily stand-ups.  
Users can add team members, fill tasks and next steps, and get a **ready-to-copy note** with auto-numbered tasks.  

---

## Features

- 📅 **Date Picker** – Default is today.  
- ⏰ **Session Selector** – First Hour or Last Hour.  
- 👤 **Add/Remove Team Members** dynamically.  
- 📝 **Tasks & 🚀 Next Steps** – Auto-numbered and easy to fill.  
- ⚡ **Real-time Note Generation** – Updates as you type.  
- 📋 **Copy to Clipboard** – Quick copy for sharing.  
- 💾 **Save & Load Notes** – Uses browser `localStorage`.  
- 🌐 **Responsive Design** – Works on desktop and mobile.  
- ✅ **Emoji-enhanced headers** for better readability.  

---

## How to Use

1. Open `index.html` in a web browser.  
2. Select the **date** and **session**.  
3. Choose a team member from the dropdown and click **Add Section**.  
4. Fill in **Tasks** and **Next Steps**.  
5. Repeat for other team members.  
6. Generated note appears on the right side.  
7. Use **Copy to Clipboard**, **Save Note**, or **Load Note** as needed.  

---

## Notes

- Member names are **case-insensitive**; duplicates are prevented.  
- Removing a member frees the slot to add them again.  
- The generated note includes **dividers** between members (except the last).  
- Note names are automatically generated in the format:  
