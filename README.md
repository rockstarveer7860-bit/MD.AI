<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MD.AI - Systematic Chat</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/lucide@latest"></script>
    <script src="https://cdn.jsdelivr.net/npm/marked/marked.min.js"></script>
    <style>
        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #3f3f46; border-radius: 10px; }
        /* Markdown Styling */
        .prose code { background: #27272a; padding: 0.2rem 0.4rem; border-radius: 4px; color: #f4f4f5; }
        .prose pre { background: #18181b; padding: 1rem; border-radius: 8px; margin: 1rem 0; overflow-x: auto; }
        .prose h1, .prose h2 { font-weight: bold; margin-top: 1rem; color: #fff; }
        .prose ul { list-style-type: disc; margin-left: 1.5rem; }
    </style>
</head>
<body class="bg-[#09090b] text-zinc-100 h-screen flex overflow-hidden font-sans">

    <aside id="sidebar" class="w-72 bg-[#121214] border-r border-zinc-800 flex flex-col hidden md:flex">
        <div class="p-4 border-b border-zinc-800">
            <h1 class="text-xl font-bold tracking-tighter bg-gradient-to-r from-emerald-400 to-cyan-400 bg-clip-text text-transparent">MD.AI SYSTEM</h1>
        </div>
        
        <div class="p-4">
            <button onclick="System.createNewChat()" class="w-full flex items-center justify-center gap-2 px-4 py-2.5 bg-zinc-100 text-black font-semibold rounded-lg hover:bg-zinc-300 transition-all">
                <i data-lucide="plus" class="w-4 h-4"></i> New Conversation
            </button>
        </div>

        <div id="history-list" class="flex-1 overflow-y-auto custom-scrollbar px-3 space-y-2">
            </div>

        <div class="p-4 bg-[#18181b] border-t border-zinc-800">
            <button onclick="UI.toggleModal('settings-modal')" class="flex items-center gap-3 w-full p-2 text-zinc-400 hover:text-white transition">
                <i data-lucide="cog" class="w-5 h-5"></i> Settings
            </button>
        </div>
    </aside>

    <main class="flex-1 flex flex-col relative">
        <div class="h-14 border-b border-zinc-800 flex items-center justify-between px-6 bg-[#09090b]/80 backdrop-blur-md sticky top-0 z-10">
            <div class="flex items-center gap-2">
                <div class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></div>
                <span id="model-indicator" class="text-xs font-mono text-zinc-500 uppercase tracking-widest">System Active</span>
            </div>
            <button onclick="System.clearAll()" class="text-xs text-zinc-600 hover:text-red-400">Purge Data</button>
        </div>

        <div id="message-flow" class="flex-1 overflow-y-auto custom-scrollbar p-6 space-y-8 max-w-4xl mx-auto w-full">
            </div>

        <div class="p-6 border-t border-zinc-800 bg-[#09090b]">
            <div class="max-w-4xl mx-auto relative group">
                <textarea id="user-input" rows="1" placeholder="Type a command or query..." 
                    class="w-full bg-[#18181b] border border-zinc-800 text-white rounded-xl py-4 pl-6 pr-16 focus:outline-none focus:border-emerald-500/50 focus:ring-1 focus:ring-emerald-500/20 resize-none transition-all"></textarea>
                <button id="send-btn" class="absolute right-3 bottom-3 p-2 bg-emerald-600 hover:bg-emerald-500 text-white rounded-lg shadow-lg shadow-emerald-900/20 transition-all">
                    <i data-lucide="arrow-up" class="w-5 h-5"></i>
                </button>
            </div>
        </div>
    </main>

    <div id="settings-modal" class="hidden fixed inset-0 bg-black/80 backdrop-blur-sm flex items-center justify-center z-50 p-4">
        <div class="bg-[#121214] border border-zinc-800 p-8 rounded-2xl w-full max-w-md shadow-2xl">
            <h3 class="text-xl font-bold mb-6 flex items-center gap-2">
                <i data-lucide="sliders" class="text-emerald-500"></i> Core Configuration
            </h3>
            <div class="space-y-5">
                <div>
                    <label class="text-xs font-bold text-zinc-500 uppercase">OpenRouter Key</label>
                    <input type="password" id="api-key" class="w-full bg-[#09090b] border border-zinc-800 rounded-lg p-3 mt-1 focus:border-emerald-500 outline-none">
                </div>
                <div>
                    <label class="text-xs font-bold text-zinc-500 uppercase">Primary Model</label>
                    <input type="text" id="model-name" class="w-full bg-[#09090b] border border-zinc-800 rounded-lg p-3 mt-1 focus:border-emerald-500 outline-none">
                </div>
                <div class="flex gap-3 pt-4">
                    <button onclick="UI.toggleModal('settings-modal')" class="flex-1 px-4 py-2 border border-zinc-800 rounded-lg hover:bg-zinc-800">Cancel</button>
                    <button onclick="System.saveSettings()" class="flex-1 px-4 py-2 bg-emerald-600 rounded-lg font-bold">Initialize</button>
                </div>
            </div>
        </div>
    </div>

    <script>
        /**
         * MD.AI SYSTEM CORE
         */
        const System = {
            state: {
                chats: JSON.parse(localStorage.getItem('md_history') || '[]'),
                activeChatId: null,
                config: JSON.parse(localStorage.getItem('md_config') || '{"apiKey":"","model":"google/gemini-2.0-flash-exp:free"}')
            },

            init() {
                lucide.createIcons();
                this.renderHistory();
                this.loadConfig();
                
                // Auto-focus input
                document.getElementById('user-input').focus();
                
                // Event Listeners
                document.getElementById('send-btn').onclick = () => this.handleMessage();
                document.getElementById('user-input').onkeydown = (e) => {
                    if(e.key === 'Enter' && !e.shiftKey) { e.preventDefault(); this.handleMessage(); }
                };
            },

            loadConfig() {
                document.getElementById('api-key').value = this.state.config.apiKey;
                document.getElementById('model-name').value = this.state.config.model;
                document.getElementById('model-indicator').innerText = this.state.config.model.split('/')[1] || 'Offline';
            },

            saveSettings() {
                this.state.config.apiKey = document.getElementById('api-key').value;
                this.state.config.model = document.getElementById('model-name').value;
                localStorage.setItem('md_config', JSON.stringify(this.state.config));
                this.loadConfig();
                UI.toggleModal('settings-modal');
            },

            createNewChat(initialPrompt = null) {
                const newChat = {
                    id: 'chat_' + Date.now(),
                    title: initialPrompt ? initialPrompt.substring(0, 25) + '...' : 'New Session',
                    timestamp: new Date().toISOString(),
                    messages: []
                };
                this.state.chats.unshift(newChat);
                this.state.activeChatId = newChat.id;
                this.sync();
                this.renderHistory();
                UI.clearDisplay();
            },

            async handleMessage() {
                const input = document.getElementById('user-input');
                const text = input.value.trim();
                if(!text) return;
                if(!this.state.config.apiKey) return UI.toggleModal('settings-modal');

                if(!this.state.activeChatId) this.createNewChat(text);

                const currentChat = this.state.chats.find(c => c.id === this.state.activeChatId);
                
                // Update Title if it's the first message
                if(currentChat.messages.length === 0) {
                    currentChat.title = text.substring(0, 30);
                }

                currentChat.messages.push({ role: 'user', content: text });
                input.value = '';
                this.renderMessages();

                // Add Thinking State
                const aiMsg = { role: 'assistant', content: '...' };
                currentChat.messages.push(aiMsg);
                this.renderMessages();

                try {
                    const response = await fetch("https://openrouter.ai/api/v1/chat/completions", {
                        method: "POST",
                        headers: {
                            "Authorization": `Bearer ${this.state.config.apiKey}`,
                            "Content-Type": "application/json"
                        },
                        body: JSON.stringify({
                            model: this.state.config.model,
                            messages: currentChat.messages.slice(0, -1) // Exclude the "..."
                        })
                    });
                    const data = await response.json();
                    aiMsg.content = data.choices[0].message.content;
                } catch (e) {
                    aiMsg.content = "SYSTEM ERROR: Check connection or API Key.";
                }

                this.sync();
                this.renderMessages();
                this.renderHistory();
            },

            switchChat(id) {
                this.state.activeChatId = id;
                this.renderMessages();
                this.renderHistory();
            },

            sync() {
                localStorage.setItem('md_history', JSON.stringify(this.state.chats));
            },

            clearAll() {
                if(confirm("Erase all conversation history?")) {
                    this.state.chats = [];
                    this.state.activeChatId = null;
                    this.sync();
                    window.location.reload();
                }
            },

            renderHistory() {
                const list = document.getElementById('history-list');
                list.innerHTML = this.state.chats.map(chat => `
                    <div onclick="System.switchChat('${chat.id}')" 
                        class="group p-3 rounded-lg cursor-pointer flex items-center justify-between transition-all ${this.state.activeChatId === chat.id ? 'bg-zinc-800 text-white' : 'text-zinc-500 hover:bg-zinc-900'}">
                        <div class="flex items-center gap-3 truncate">
                            <i data-lucide="message-square" class="w-4 h-4 flex-shrink-0"></i>
                            <span class="text-sm truncate">${chat.title}</span>
                        </div>
                    </div>
                `).join('');
                lucide.createIcons();
            },

            renderMessages() {
                const flow = document.getElementById('message-flow');
                const chat = this.state.chats.find(c => c.id === this.state.activeChatId);
                if(!chat) return;

                flow.innerHTML = chat.messages.map(m => `
                    <div class="flex gap-5 ${m.role === 'user' ? 'flex-row-reverse' : ''}">
                        <div class="w-8 h-8 rounded bg-zinc-800 flex items-center justify-center flex-shrink-0 border border-zinc-700">
                            <i data-lucide="${m.role === 'user' ? 'user' : 'bot'}" class="w-4 h-4 ${m.role === 'user' ? 'text-emerald-400' : 'text-cyan-400'}"></i>
                        </div>
                        <div class="flex-1 prose prose-invert max-w-none">
                            <div class="text-zinc-300 leading-relaxed">
                                ${marked.parse(m.content)}
                            </div>
                        </div>
                    </div>
                `).join('');
                flow.scrollTop = flow.scrollHeight;
                lucide.createIcons();
            }
        };

        const UI = {
            toggleModal: (id) => document.getElementById(id).classList.toggle('hidden'),
            clearDisplay: () => document.getElementById('message-flow').innerHTML = ''
        };

        System.init();
    </script>
</body>
</html>

