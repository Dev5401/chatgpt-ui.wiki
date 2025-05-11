Here’s a complete **starter GitHub Wiki page** for your **ChatGPT UI** project. You can use this as your `Home` wiki page or customize it further by splitting it into sections later.

---

## 🧠 ChatGPT UI

A sleek, React-based interface for interacting with a ChatGPT-like model. This project mimics the OpenAI ChatGPT experience with support for dynamic conversations, clean design, and extendable features.

---

### ✨ Features

* ✅ Real-time chat interface with multi-turn conversation
* ✅ Markdown & code block rendering
* ✅ Auto-scrolling with input focus
* ✅ Sidebar with conversation history (in progress)
* ✅ Responsive design for desktop & mobile
* ✅ Test coverage reporting with Codecov

---

### 🚀 Getting Started

#### 1. **Clone the repository**

```bash
git clone https://github.com/your-username/chatgpt-ui.git
cd chatgpt-ui
```

#### 2. **Install dependencies**

```bash
npm install
```

#### 3. **Set environment variables**

Create a `.env` file and add:

```
OPENAI_API_KEY=your_openai_api_key
```

#### 4. **Run locally**

```bash
npm start
```

---

### 🧪 Testing & Coverage

Run tests using:

```bash
npm test
```

To view test coverage locally:

```bash
npx jest --coverage
```

Coverage is also uploaded to [[Codecov](https://app.codecov.io/)](https://app.codecov.io/) for pull request insights.

---

### 🗃️ Folder Structure

```
/src
 ├── components        # Reusable UI components
 ├── pages             # Page-level components (Chat)
 ├── hooks             # Custom React hooks
 ├── utils             # Utility functions
 └── styles            # CSS/SCSS files
```

---

### 💬 UI Behavior Notes

* The input box is **centered** when there are no messages.
* Once a conversation starts, the input box is **anchored to the bottom** like a typical chat UI.
* Scrollbar now has proper padding to avoid overlapping message blocks.
* Sidebar (WIP) will display recent conversation history with timestamps.

---

### 🌐 Deployment

You can deploy this app easily using [[Vercel](https://vercel.com/)](https://vercel.com/):

```bash
npm run build
```

Then connect the repo on Vercel and set up environment variables.

---

### 📄 License

MIT License