<template>
  <section class="chat-shell">
    <div>FE Based SignalR | Lib</div>
    <div class="card">
      <header class="card-header">
        <div class="title-wrap">
          <h1 class="title">Team Chat</h1>
          <span class="status">
            <span class="dot" :class="{ online: isConnected }"></span>
            <span>{{ isConnected ? 'Connected' : 'Connecting…' }}</span>
          </span>
        </div>
      </header>

      <main class="messages" ref="msgPane" aria-live="polite">
        <div v-for="(m, i) in messages"
             :key="i"
             class="msg"
             :class="m.mine ? 'mine' : 'theirs'">
          <div class="bubble">
            <div class="meta">
              <span class="author">{{ m.user }}</span>
              <time class="stamp">{{ m.time }}</time>
            </div>
            <p class="text">{{ m.message }}</p>
          </div>
        </div>

        <div v-if="!messages.length" class="empty">
          Start the conversation…
        </div>
      </main>

      <footer class="composer">
        <form @submit.prevent="sendMessage" class="form">
          <label class="sr-only" for="user">Your name</label>
          <input id="user"
                 v-model.trim="user"
                 type="text"
                 class="input name"
                 placeholder="Your name"
                 autocomplete="off" />
          <label class="sr-only" for="message">Message</label>
          <input id="message"
                 v-model.trim="message"
                 type="text"
                 class="input message"
                 placeholder="Type a message and press Enter"
                 autocomplete="off"
                 :disabled="!isConnected" />
          <button class="btn" type="submit" :disabled="!canSend">
            Send
          </button>
        </form>
      </footer>
    </div>
  </section>
</template>

<script setup>
  import { ref, onMounted, nextTick, computed } from "vue";
  import connection from "./signalrFE";

  const user = ref("");
  const message = ref("");
  const messages = ref([]);
  const isConnected = ref(false);
  const msgPane = ref(null);

  onMounted(async () => {
    try {
      await connection.start();
      isConnected.value = true;
    } catch (e) {
      isConnected.value = false;
      console.error("SignalR connect failed:", e);
    }

    connection.on("ReceiveMessage", (userName, msg) => {
      pushMessage(userName, msg);
    });
  });

  const canSend = computed(() => isConnected.value && user.value && message.value);

  const sendMessage = () => {
    if (!canSend.value) return;
    connection.invoke("SendMessage", user.value, message.value).catch(console.error);
    message.value = "";
  }

  const pushMessage = (userName, msg) => {
    messages.value.push({
      user: userName,
      message: msg,
      time: new Date().toLocaleTimeString([], { hour: "2-digit", minute: "2-digit" }),
      mine: userName === user.value,
    });
    nextTick(() => {
      msgPane.value?.scrollTo({ top: msgPane.value.scrollHeight, behavior: "smooth" });
    });
  }
</script>

<style scoped>
  /* ---------- Theme ---------- */
  :root {
    --bg: #f6f7fb;
    --card: #ffffff;
    --ink: #1f2937;
    --muted: #6b7280;
    --line: #e5e7eb;
    --accent: #2563eb; /* primary */
    --accent-ink: #ffffff;
    --bubble-me: #e9f0ff;
    --bubble-them: #f3f4f6;
    --shadow: 0 8px 24px rgba(0, 0, 0, 0.08);
    --radius: 16px;
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --bg: #0f172a;
      --card: #111827;
      --ink: #e5e7eb;
      --muted: #a1a1aa;
      --line: #1f2937;
      --accent: #3b82f6;
      --accent-ink: #0b1020;
      --bubble-me: #0b244a;
      --bubble-them: #1f2937;
      --shadow: 0 8px 24px rgba(0, 0, 0, 0.4);
    }
  }

  /* ---------- Layout ---------- */
  .chat-shell {
    min-height: 100vh;
    background: var(--bg);
    display: grid;
    place-items: center;
    padding: 24px;
    box-sizing: border-box;
    font-family: ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, "Helvetica Neue", Arial, "Noto Sans", "Apple Color Emoji", "Segoe UI Emoji";
    color: var(--ink);
  }

  .card {
    background: var(--card);
    width: min(920px, 100%);
    height: min(78vh, 820px);
    border-radius: var(--radius);
    box-shadow: var(--shadow);
    display: grid;
    grid-template-rows: auto 1fr auto;
    overflow: hidden;
    border: 1px solid var(--line);
  }

  /* ---------- Header ---------- */
  .card-header {
    padding: 18px 22px;
    border-bottom: 1px solid var(--line);
    background: linear-gradient(to bottom, rgba(0,0,0,0.02), transparent);
  }

  .title-wrap {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
  }

  .title {
    font-size: 18px;
    font-weight: 600;
    margin: 0;
  }

  .status {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 12px;
    color: var(--muted);
  }

  .dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background: var(--muted);
    display: inline-block;
  }

    .dot.online {
      background: #10b981;
      box-shadow: 0 0 0 3px rgba(16, 185, 129, 0.15);
    }

  /* ---------- Messages ---------- */
  .messages {
    padding: 18px;
    overflow: auto;
    background: radial-gradient(1200px 300px at 80% -50%, rgba(37,99,235,0.06), transparent), radial-gradient(1000px 300px at -20% 120%, rgba(37,99,235,0.06), transparent);
  }

  .empty {
    margin: auto;
    color: var(--muted);
    font-size: 14px;
    text-align: center;
  }

  .msg {
    display: flex;
    margin: 8px 0;
  }

    .msg.mine {
      justify-content: flex-end;
    }

    .msg.theirs {
      justify-content: flex-start;
    }

  .bubble {
    max-width: min(70ch, 74%);
    background: var(--bubble-them);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 10px 12px;
    box-sizing: border-box;
  }

  .msg.mine .bubble {
    background: var(--bubble-me);
    border-color: rgba(37, 99, 235, 0.25);
  }

  .meta {
    display: flex;
    align-items: baseline;
    gap: 10px;
    margin-bottom: 4px;
  }

  .author {
    font-weight: 600;
    font-size: 12px;
  }

  .stamp {
    font-size: 11px;
    color: var(--muted);
  }

  .text {
    margin: 0;
    line-height: 1.45;
    word-wrap: break-word;
    white-space: pre-wrap;
    font-size: 14px;
  }

  /* ---------- Composer ---------- */
  .composer {
    padding: 14px;
    border-top: 1px solid var(--line);
    background: linear-gradient(to top, rgba(0,0,0,0.02), transparent);
  }

  .form {
    display: grid;
    grid-template-columns: 180px 1fr 108px;
    gap: 10px;
  }

  @media (max-width: 720px) {
    .form {
      grid-template-columns: 1fr 1fr;
    }

    .btn {
      grid-column: 1 / -1;
    }
  }

  .input {
    border: 1px solid var(--line);
    background: var(--card);
    color: var(--ink);
    border-radius: 12px;
    padding: 12px 12px;
    font-size: 14px;
    outline: none;
    transition: border-color .15s ease, box-shadow .15s ease;
  }

    .input:focus {
      border-color: var(--accent);
      box-shadow: 0 0 0 3px rgba(37, 99, 235, 0.15);
    }

    .input:disabled {
      opacity: .6;
      cursor: not-allowed;
    }

  .btn {
    border: none;
    background: var(--accent);
    color: var(--accent-ink);
    border-radius: 12px;
    font-weight: 600;
    font-size: 14px;
    padding: 0 18px;
    cursor: pointer;
    transition: filter .15s ease, transform .02s ease-in-out, box-shadow .15s ease;
    box-shadow: 0 6px 14px rgba(37, 99, 235, 0.25);
  }

    .btn:disabled {
      filter: grayscale(30%);
      opacity: .7;
      cursor: not-allowed;
      box-shadow: none;
    }

    .btn:not(:disabled):active {
      transform: translateY(1px);
    }

  /* ---------- helpers ---------- */
  .sr-only {
    position: absolute;
    width: 1px;
    height: 1px;
    padding: 0;
    margin: -1px;
    overflow: hidden;
    clip: rect(0,0,0,0);
    border: 0;
  }
</style>
