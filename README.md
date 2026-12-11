<!DOCTYPE html>
<html lang="uk" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Shostkish // Dev Terminal</title>
    <!-- Підключення Tailwind CSS для адаптивної сітки та утиліт -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Підключення моноширинного шрифту JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
    
    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        mono: ['"JetBrains Mono"', 'monospace'],
                    },
                    colors: {
                        term: {
                            bg: '#0d0f12',
                            card: '#14171c',
                            border: '#252a33',
                            accent: '#4ade80', // Термінальний зелений
                            muted: '#8b949e',
                            text: '#e6edf3'
                        }
                    }
                }
            }
        }
    </script>

    <style>
        /* Базові стилі та ретро-ефект сканлайнів */
        body {
            background-color: #0d0f12;
            color: #e6edf3;
            font-family: 'JetBrains Mono', monospace;
            overflow-x: hidden;
        }

        /* Легка CRT-сітка на фоні */
        .crt-overlay {
            background: linear-gradient(
                rgba(18, 16, 16, 0) 50%, 
                rgba(0, 0, 0, 0.25) 50%
            );
            background-size: 100% 4px;
            pointer-events: none;
        }

        /* Анімація блимаючого курсора терміналу */
        @keyframes blink {
            0%, 49% { opacity: 1; }
            50%, 100% { opacity: 0; }
        }
        .cursor-blink {
            animation: blink 1s infinite;
        }

        /* Плавна поява блоків */
        @keyframes fadeUp {
            from {
                opacity: 0;
                transform: translateY(12px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }
        .animate-fade-up {
            animation: fadeUp 0.5s ease-out forwards;
        }

        /* Піксельна рамка для аватара */
        .pixel-border {
            box-shadow: 
                0 -3px 0 0 #252a33,
                0 3px 0 0 #252a33,
                -3px 0 0 0 #252a33,
                3px 0 0 0 #252a33;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col justify-center items-center p-4 sm:p-6 relative selection:bg-term-accent selection:text-term-bg">

    <!-- Декоративний шар ретро-сканлайнів -->
    <div class="crt-overlay fixed inset-0 z-50 opacity-30"></div>

    <!-- Головний контейнер візитівки -->
    <main class="w-full max-w-2xl bg-term-card border border-term-border rounded-lg shadow-2xl overflow-hidden animate-fade-up relative z-10">
        
        <!-- Верхня панель терміналу (Window Header) -->
        <header class="bg-[#1a1e24] border-b border-term-border px-4 py-2.5 flex items-center justify-between">
            <div class="flex items-center space-x-2">
                <span class="w-3 h-3 rounded-full bg-red-500/80 inline-block"></span>
                <span class="w-3 h-3 rounded-full bg-yellow-500/80 inline-block"></span>
                <span class="w-3 h-3 rounded-full bg-green-500/80 inline-block"></span>
            </div>
            <div class="text-xs text-term-muted tracking-wider">
                shostkish@github:~
            </div>
            <div class="text-xs text-term-accent font-medium">
                [ONLINE]
            </div>
        </header>

        <!-- Основний контент -->
        <div class="p-6 sm:p-8 space-y-8">
            
            <!-- Секція профілю: Аватар + Заголовок -->
            <section class="flex flex-col sm:flex-row items-center sm:items-start gap-6 text-center sm:text-left">
                <!-- Сірий квадратний піксельний аватар (SVG без зовнішніх картинок) -->
                <div class="w-24 h-24 sm:w-28 sm:h-28 bg-[#22262e] pixel-border flex-shrink-0 flex items-center justify-center relative group overflow-hidden">
                    <svg viewBox="0 0 16 16" class="w-20 h-20 transition-transform duration-300 group-hover:scale-110" shape-rendering="crispEdges">
                        <!-- Фон -->
                        <rect width="16" height="16" fill="#2a2f3a"/>
                        <!-- Піксельний силует / маскот у сірих тонах -->
                        <rect x="4" y="3" width="8" height="2" fill="#9ca3af"/>
                        <rect x="3" y="5" width="10" height="6" fill="#6b7280"/>
                        <!-- Очі (термінальний акцент) -->
                        <rect x="5" y="7" width="2" height="2" fill="#4ade80"/>
                        <rect x="9" y="7" width="2" height="2" fill="#4ade80"/>
                        <!-- Нижня частина -->
                        <rect x="4" y="11" width="8" height="2" fill="#4b5563"/>
                        <rect x="2" y="13" width="12" height="3" fill="#374151"/>
                    </svg>
                </div>

                <!-- Ім'я та статус -->
                <div class="space-y-2 flex-1">
                    <div class="text-xs text-term-accent uppercase tracking-widest">
                        &gt; whoami
                    </div>
                    <h1 class="text-2xl sm:text-3xl font-bold text-term-text tracking-tight">
                        Шосткіш <span class="text-term-muted font-normal text-lg sm:text-xl">(Shostkish)</span><span class="cursor-blink text-term-accent">_</span>
                    </h1>
                    <p class="text-sm sm:text-base text-term-muted leading-relaxed">
                        Розробник ігор, системних утиліт та низькорівневого коду. Люблю чисту архітектуру, ретро-естетику та мінімалізм без зайвого шуму.
                    </p>
                </div>
            </section>

            <!-- Розділювач -->
            <div class="border-t border-dashed border-term-border"></div>

            <!-- Секція стеку технологій -->
            <section class="space-y-3">
                <h2 class="text-xs text-term-muted uppercase tracking-widest flex items-center gap-2">
                    <span class="text-term-accent">$</span> cat ./stack.json
                </h2>
                <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
                    <!-- C# -->
                    <div class="bg-[#181c22] border border-term-border hover:border-term-accent/60 transition-colors p-3.5 rounded flex items-center justify-between group">
                        <div>
                            <div class="font-bold text-term-text group-hover:text-term-accent transition-colors">C#</div>
                            <div class="text-xs text-term-muted">.NET / Game Logic</div>
                        </div>
                        <span class="text-xs px-2 py-0.5 bg-term-bg border border-term-border rounded text-term-muted">MAIN</span>
                    </div>

                    <!-- Godot 4 -->
                    <div class="bg-[#181c22] border border-term-border hover:border-term-accent/60 transition-colors p-3.5 rounded flex items-center justify-between group">
                        <div>
                            <div class="font-bold text-term-text group-hover:text-term-accent transition-colors">Godot 4</div>
                            <div class="text-xs text-term-muted">2D / 3D Engine</div>
                        </div>
                        <span class="text-xs px-2 py-0.5 bg-term-bg border border-term-border rounded text-term-muted">GAME</span>
                    </div>

                    <!-- C -->
                    <div class="bg-[#181c22] border border-term-border hover:border-term-accent/60 transition-colors p-3.5 rounded flex items-center justify-between group">
                        <div>
                            <div class="font-bold text-term-text group-hover:text-term-accent transition-colors">C</div>
                            <div class="text-xs text-term-muted">Low-level / Memory</div>
                        </div>
                        <span class="text-xs px-2 py-0.5 bg-term-bg border border-term-border rounded text-term-muted">CORE</span>
                    </div>
                </div>
            </section>

            <!-- Секція вибраних проєктів -->
            <section class="space-y-3">
                <h2 class="text-xs text-term-muted uppercase tracking-widest flex items-center gap-2">
                    <span class="text-term-accent">$</span> ls -la ./projects
                </h2>
                <div class="space-y-2.5">
                    <!-- Проєкт 1 -->
                    <a href="https://github.com" target="_blank" rel="noopener noreferrer" 
                       class="block bg-[#181c22] border border-term-border hover:border-term-accent transition-all p-3.5 rounded group">
                        <div class="flex items-center justify-between">
                            <span class="font-medium text-term-text group-hover:text-term-accent transition-colors">
                                [01] Retro-Engine-Core
                            </span>
                            <span class="text-xs text-term-muted group-hover:translate-x-1 transition-transform">
                                -&gt; GitHub
                            </span>
                        </div>
                        <p class="text-xs text-term-muted mt-1">
                            Мінімалістичний рушій та набір інструментів для ретро-ігор на Godot 4 та C#.
                        </p>
                    </a>

                    <!-- Проєкт 2 -->
                    <a href="https://github.com" target="_blank" rel="noopener noreferrer" 
                       class="block bg-[#181c22] border border-term-border hover:border-term-accent transition-all p-3.5 rounded group">
                        <div class="flex items-center justify-between">
                            <span class="font-medium text-term-text group-hover:text-term-accent transition-colors">
                                [02] C-Memory-Allocator
                            </span>
                            <span class="text-xs text-term-muted group-hover:translate-x-1 transition-transform">
                                -&gt; GitHub
                            </span>
                        </div>
                        <p class="text-xs text-term-muted mt-1">
                            Кастомний алокатор пам'яті та утиліти для швидкої роботи зі структурами даних на чистому C.
                        </p>
                    </a>
                </div>
            </section>

            <!-- Секція дій: Кнопки GitHub та копіювання контакту -->
            <section class="pt-2 flex flex-col sm:flex-row gap-3">
                <!-- Кнопка переходу на GitHub -->
                <a href="https://github.com" target="_blank" rel="noopener noreferrer"
                   class="flex-1 bg-term-accent text-term-bg font-bold text-sm py-3 px-4 rounded text-center hover:bg-green-400 active:scale-[0.99] transition-all flex items-center justify-center gap-2 shadow-lg shadow-green-500/10">
                    <svg class="w-4 h-4 fill-current" viewBox="0 0 24 24">
                        <path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/>
                    </svg>
                    <span>Профіль GitHub</span>
                </a>

                <!-- Кнопка копіювання контакту -->
                <button id="copyContactBtn" type="button"
                        class="flex-1 bg-[#181c22] border border-term-border text-term-text font-medium text-sm py-3 px-4 rounded hover:border-term-accent hover:text-term-accent active:scale-[0.99] transition-all flex items-center justify-center gap-2 cursor-pointer">
                    <svg class="w-4 h-4 stroke-current fill-none" stroke-width="2" viewBox="0 0 24 24">
                        <rect x="9" y="9" width="13" height="13" rx="2" ry="2"></rect>
                        <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1"></path>
                    </svg>
                    <span id="copyBtnText">Скопіювати контакт</span>
                </button>
            </section>

        </div>

        <!-- Нижній футер -->
        <footer class="bg-[#111418] border-t border-term-border px-6 py-3 flex flex-col sm:flex-row items-center justify-between text-xs text-term-muted gap-2">
            <span>// Зібрано з мінімалізмом</span>
            <span>UTF-8 • 2026 • Shostkish</span>
        </footer>
    </main>

    <!-- Спливаюче повідомлення (Toast) замість alert() -->
    <div id="toastNotification" 
         class="fixed bottom-5 right-5 bg-term-card border border-term-accent text-term-text px-4 py-2.5 rounded shadow-xl text-xs flex items-center gap-2 transform translate-y-20 opacity-0 transition-all duration-300 z-50">
        <span class="text-term-accent font-bold">[OK]</span>
        <span id="toastMessage">Контакт скопійовано в буфер обміну!</span>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const copyBtn = document.getElementById('copyContactBtn');
            const copyBtnText = document.getElementById('copyBtnText');
            const toast = document.getElementById('toastNotification');
            const toastMessage = document.getElementById('toastMessage');

            // Контактні дані для копіювання (можна замінити на свій email або Telegram)
            const contactValue = 'shostkish@dev.ua';
            let toastTimeout;

            // Функція показу сповіщення
            function showToast(message) {
                toastMessage.textContent = message;
                toast.classList.remove('translate-y-20', 'opacity-0');
                
                clearTimeout(toastTimeout);
                toastTimeout = setTimeout(() => {
                    toast.classList.add('translate-y-20', 'opacity-0');
                }, 3000);
            }

            // Обробник кліку на кнопку копіювання
            copyBtn.addEventListener('click', () => {
                // Використовуємо тимчасове поле для надійного копіювання в будь-якому середовищі
                const tempInput = document.createElement('textarea');
                tempInput.value = contactValue;
                tempInput.style.position = 'fixed';
                tempInput.style.opacity = '0';
                document.body.appendChild(tempInput);
                tempInput.select();

                try {
                    document.execCommand('copy');
                    copyBtnText.textContent = 'Скопійовано!';
                    showToast(`Скопійовано: ${contactValue}`);
                    
                    setTimeout(() => {
                        copyBtnText.textContent = 'Скопіювати контакт';
                    }, 2000);
                } catch (err) {
                    showToast('Не вдалося скопіювати контакт');
                } finally {
                    document.body.removeChild(tempInput);
                }
            });
        });
    </script>
</body>
</html>
