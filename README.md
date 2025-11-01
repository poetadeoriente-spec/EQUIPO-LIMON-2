<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Sopa de Letras</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        /* Estilos personalizados para el juego */
        body {
            font-family: 'Inter', sans-serif;
            touch-action: none; /* Deshabilita el zoom/pan táctil */
        }

        #grid-container {
            display: grid;
            border: 2px solid #334155; /* slate-700 */
            user-select: none; /* Evita la selección de texto */
        }

        .grid-cell {
            width: 100%;
            aspect-ratio: 1 / 1; /* Celdas cuadradas */
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 1rem; /* text-base */
            md:font-size: 1.125rem; /* md:text-lg */
            font-weight: 600; /* font-semibold */
            text-transform: uppercase;
            cursor: pointer;
            border: 1px solid #cbd5e1; /* slate-300 */
            transition: background-color 0.1s;
        }

        /* Celda seleccionada temporalmente */
        .grid-cell.selected {
            background-color: #67e8f9; /* cyan-300 */
            opacity: 0.8;
        }

        /* Celda que forma parte de una palabra encontrada */
        .grid-cell.found {
            background-color: #4ade80; /* green-400 */
            color: #1e3a8a; /* blue-900 */
        }

        /* Palabra encontrada en la lista */
        .word-item.found {
            text-decoration: line-through;
            color: #6b7280; /* gray-500 */
        }

        /* Contenedor del juego para centrar */
        .game-wrapper {
            max-width: 90vw;
            width: 500px;
        }
    </style>
</head>
<body class="bg-slate-100 text-slate-800 flex items-center justify-center min-h-screen p-4">

    <div class="game-wrapper w-full max-w-lg">
        <div class="bg-white p-6 md:p-8 rounded-xl shadow-2xl">
            
            <h1 class="text-3xl md:text-4xl font-bold text-center text-blue-800 mb-6">Sopa de Letras</h1>

            <div class="flex flex-col md:flex-row gap-6 md:gap-8">
                <!-- Columna de la Sopa de Letras -->
                <div class="flex-1">
                    <div id="grid-container" class="rounded-lg overflow-hidden shadow-lg">
                        <!-- Las celdas se generan con JavaScript -->
                    </div>
                </div>

                <!-- Columna de Palabras y Controles -->
                <div class="w-full md:w-56 flex-shrink-0">
                    <h2 class="text-xl font-semibold text-slate-700 mb-3">Palabras a encontrar:</h2>
                    <div id="word-list" class="space-y-1.5 text-lg">
                        <!-- La lista de palabras se genera con JavaScript -->
                    </div>

                    <div id="message-box" class="mt-4 p-3 text-center rounded-md text-white font-semibold hidden">
                        <!-- Mensaje de victoria -->
                    </div>

                    <button id="reset-button" class="w-full bg-blue-700 text-white font-bold py-3 px-4 rounded-lg shadow-md hover:bg-blue-800 transition duration-200 mt-6 text-lg">
                        Nuevo Juego
                    </button>
                </div>
            </div>
        </div>
    </div>

    <script>
        document.addEventListener('DOMContentLoaded', () => {

            const gridContainer = document.getElementById('grid-container');
            const wordListContainer = document.getElementById('word-list');
            const resetButton = document.getElementById('reset-button');
            const messageBox = document.getElementById('message-box');

            const GRID_SIZE = 13;
            let words = [
                { word: 'MATRIMONIO', found: false },
                { word: 'DIVORCIO', found: false },
                { word: 'CONCUBINATO', found: false },
                { word: 'FILIACION', found: false },
                { word: 'PATERNIDAD', found: false },
                { word: 'MATERNIDAD', found: false },
                { word: 'ADOPCION', found: false },
                { word: 'PATRIA', found: false },
                { word: 'POTESTAD', found: false },
                { word: 'GUARDA', found: false },
                { word: 'CUSTODIA', found: false },
                { word: 'ALIMENTOS', found: false }
            ];

            let grid = []; // Array 2D para las letras
            let isSelecting = false;
            let selection = []; // [{row, col, cellEl}]
            
            // Direcciones: [fila, columna]
            const directions = [
                [0, 1],   // Horizontal
                [1, 0],   // Vertical
                [1, 1],   // Diagonal abajo-derecha
                [0, -1],  // Horizontal (inversa)
                [-1, 0],  // Vertical (inversa)
                [-1, -1], // Diagonal arriba-izquierda
                [1, -1],  // Diagonal abajo-izquierda
                [-1, 1]   // Diagonal arriba-derecha
            ];

            function initializeGame() {
                // 1. Reiniciar estado
                grid = Array(GRID_SIZE).fill(null).map(() => Array(GRID_SIZE).fill(null));
                words.forEach(w => w.found = false);
                selection = [];
                isSelecting = false;
                
                // 2. Colocar palabras
                placeWords();
                
                // 3. Rellenar espacios vacíos
                fillGridWithRandomLetters();
                
                // 4. Renderizar todo
                renderGrid();
                renderWordList();
                
                // 5. Ocultar mensaje de victoria
                messageBox.classList.add('hidden');
                messageBox.classList.remove('bg-green-500');
            }

            function placeWords() {
                // Ordenar las palabras de más larga a más corta.
                // Esto hace que sea mucho más probable que las palabras difíciles quepan primero.
                const sortedWords = [...words].sort((a, b) => b.word.length - a.word.length);

                // const alphabet = 'ABCDEFGHIJKLMNÑOPQRSTUVWXYZ'; // Esta línea no es necesaria aquí
                for (const wordObj of sortedWords) {
                    const word = wordObj.word;
                    let placed = false;
                    let attempts = 0;
                    
                    // Aumentamos los intentos a 500 para asegurar la colocación
                    while (!placed && attempts < 500) {
                        attempts++;
                        const dir = directions[Math.floor(Math.random() * directions.length)];
                        const startRow = Math.floor(Math.random() * GRID_SIZE);
                        const startCol = Math.floor(Math.random() * GRID_SIZE);

                        if (canPlaceWord(word, startRow, startCol, dir)) {
                            for (let i = 0; i < word.length; i++) {
                                const row = startRow + i * dir[0];
                                const col = startCol + i * dir[1];
                                grid[row][col] = word[i];
                            }
                            placed = true;
                        }
                    }
                    if (!placed) {
                        console.error(`No se pudo colocar la palabra: ${word}`);
                    }
                }
            }
            
            function canPlaceWord(word, r, c, dir) {
                for (let i = 0; i < word.length; i++) {
                    const row = r + i * dir[0];
                    const col = c + i * dir[1];
                    
                    // Fuera de los límites
                    if (row < 0 || row >= GRID_SIZE || col < 0 || col >= GRID_SIZE) {
                        return false;
                    }
                    // Celda ocupada por otra letra
                    if (grid[row][col] !== null && grid[row][col] !== word[i]) {
                        return false;
                    }
                }
                return true;
            }

            function fillGridWithRandomLetters() {
                const alphabet = 'ABCDEFGHIJKLMNÑOPQRSTUVWXYZ';
                for (let r = 0; r < GRID_SIZE; r++) {
                    for (let c = 0; c < GRID_SIZE; c++) {
                        if (grid[r][c] === null) {
                            grid[r][c] = alphabet[Math.floor(Math.random() * alphabet.length)];
                        }
                    }
                }
            }

            function renderGrid() {
                gridContainer.innerHTML = '';
                gridContainer.style.gridTemplateColumns = `repeat(${GRID_SIZE}, 1fr)`;

                for (let r = 0; r < GRID_SIZE; r++) {
                    for (let c = 0; c < GRID_SIZE; c++) {
                        const cell = document.createElement('div');
                        cell.classList.add('grid-cell');
                        cell.dataset.row = r;
                        cell.dataset.col = c;
                        cell.textContent = grid[r][c];
                        gridContainer.appendChild(cell);
                    }
                }
            }

            function renderWordList() {
                wordListContainer.innerHTML = '';
                for (const wordObj of words) {
                    const item = document.createElement('div');
                    item.textContent = wordObj.word;
                    item.classList.add('word-item');
                    if (wordObj.found) {
                        item.classList.add('found');
                    }
                    wordListContainer.appendChild(item);
                }
            }

            // --- Lógica de Selección ---

            function getCellFromEvent(event) {
                const target = (event.touches ? event.touches[0].target : event.target);
                if (target && target.classList.contains('grid-cell')) {
                    return target;
                }
                // Manejar toques que terminan fuera del grid
                if (!target.classList.contains('grid-cell') && event.touches) {
                    const touch = event.touches[0];
                    const element = document.elementFromPoint(touch.clientX, touch.clientY);
                    if(element && element.classList.contains('grid-cell')) {
                        return element;
                    }
                }
                return null;
            }

            function handleSelectionStart(event) {
                const cell = getCellFromEvent(event);
                if (!cell) return;
                
                isSelecting = true;
                selection = [{
                    row: parseInt(cell.dataset.row),
                    col: parseInt(cell.dataset.col),
                    cellEl: cell
                }];
                cell.classList.add('selected');
            }

            function handleSelectionMove(event) {
                if (!isSelecting) return;
                
                const cell = getCellFromEvent(event);
                if (!cell) return;

                const startCell = selection[0];
                const endRow = parseInt(cell.dataset.row);
                const endCol = parseInt(cell.dataset.col);

                // Limpiar selección previa (visual)
                selection.forEach(s => s.cellEl.classList.remove('selected'));
                
                // Calcular la nueva línea
                selection = getCellsInLine(startCell.row, startCell.col, endRow, endCol);
                
                // Aplicar nueva selección (visual)
                selection.forEach(s => s.cellEl.classList.add('selected'));
            }

            function handleSelectionEnd(event) {
                if (!isSelecting) return;
                isSelecting = false;
                
                checkSelection();
                
                // Limpiar visualmente
                selection.forEach(s => s.cellEl.classList.remove('selected'));
                selection = [];
            }
            
            function getCellsInLine(r1, c1, r2, c2) {
                const lineCells = [];
                const dr = Math.sign(r2 - r1); // Dirección fila (-1, 0, 1)
                const dc = Math.sign(c2 - c1); // Dirección columna (-1, 0, 1)
                
                // Determinar si es una línea válida (horizontal, vertical, diagonal)
                const isDiagonal = Math.abs(r2 - r1) === Math.abs(c2 - c1);
                const isHorizontal = r1 === r2;
                const isVertical = c1 === c2;

                if (!isDiagonal && !isHorizontal && !isVertical) {
                    // Si no es línea recta, solo devolver la celda inicial
                    const startCellEl = gridContainer.querySelector(`[data-row='${r1}'][data-col='${c1}']`);
                    return [{ row: r1, col: c1, cellEl: startCellEl }];
                }
                
                let r = r1;
                let c = c1;
                
                while (true) {
                    const cellEl = gridContainer.querySelector(`[data-row='${r}'][data-col='${c}']`);
                    if(cellEl) {
                         lineCells.push({ row: r, col: c, cellEl: cellEl });
                    }
                   
                    if (r === r2 && c === c2) {
                        break; // Llegamos al final
                    }
                    r += dr;
                    c += dc;
                }
                
                return lineCells;
            }

            function checkSelection() {
                if (selection.length < 2) return;

                let selectedWord = '';
                for (const s of selection) {
                    selectedWord += grid[s.row][s.col];
                }
                
                const reversedWord = selectedWord.split('').reverse().join('');

                const wordFound = words.find(w => !w.found && (w.word === selectedWord || w.word === reversedWord));

                if (wordFound) {
                    wordFound.found = true;
                    selection.forEach(s => s.cellEl.classList.add('found'));
                    renderWordList();
                    checkWin();
                }
            }

            function checkWin() {
                const allFound = words.every(w => w.found);
                if (allFound) {
                    messageBox.textContent = '¡Ganaste!';
                    messageBox.classList.remove('hidden');
                    messageBox.classList.add('bg-green-500');
                }
            }
            
            // --- Event Listeners ---
            
            // Ratón
            gridContainer.addEventListener('mousedown', handleSelectionStart);
            gridContainer.addEventListener('mouseover', handleSelectionMove);
            document.addEventListener('mouseup', handleSelectionEnd); // En todo el documento
            
            // Táctil
            gridContainer.addEventListener('touchstart', (e) => {
                e.preventDefault(); // Evita scroll
                handleSelectionStart(e);
            }, { passive: false });
            
            gridContainer.addEventListener('touchmove', (e) => {
                e.preventDefault(); // Evita scroll
                handleSelectionMove(e);
            }, { passive: false });
            
            document.addEventListener('touchend', (e) => {
                // e.preventDefault(); // No prevenir aquí, puede afectar otros elementos
                handleSelectionEnd(e);
            });
            
            resetButton.addEventListener('click', initializeGame);

            // Iniciar el juego
            initializeGame();
        });
    </script>
</body>
</html>



[index.htlm.txt](https://github.com/user-attachments/files/23281810/index.htlm.txt)
