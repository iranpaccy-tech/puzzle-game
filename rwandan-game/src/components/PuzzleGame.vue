<template>
  <div class="puzzle-container">
    <!-- Level Selection -->
    <div v-if="gameState === 'selection'" class="level-selection">
      <h2>Select a Historical Figure</h2>
      <div class="figures-grid">
        <div
          v-for="(figure, index) in historicalFigures"
          :key="index"
          class="figure-card"
          @click="startGame(index)"
        >
          <img :src="`./figures/fig${index + 1}.jpeg`" :alt="figure.name" />
          <div class="figure-info">
            <h3>{{ figure.name }}</h3>
            <p>{{ figure.title }}</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Game Play -->
    <div v-else-if="gameState === 'playing'" class="game-section">
      <div class="game-header">
        <div class="info-box">
          <h2>{{ currentFigure.name }}</h2>
          <p class="figure-title">{{ currentFigure.title }}</p>
        </div>
        <div class="score-box">
          <div class="score">
            <span class="score-label">Moves:</span>
            <span class="score-value">{{ moves }}</span>
          </div>
        </div>
      </div>

      <div class="game-content">
        <div class="puzzle-board">
          <div
            v-for="(piece, index) in puzzleBoard"
            :key="index"
            class="puzzle-slot"
            :class="{ empty: piece === null }"
            @click="movePiece(index)"
          >
            <div v-if="piece !== null" class="puzzle-piece">
              <div
                class="piece-image"
                :style="{
                  backgroundImage: `url('./figures/fig${currentFigureIndex + 1}.jpeg')`,
                  backgroundPosition: getPiecePosition(piece),
                  backgroundSize: '300px 300px'
                }"
              >
                <span class="piece-number">{{ piece + 1 }}</span>
              </div>
            </div>
          </div>
        </div>

        <div class="game-controls">
          <button class="btn btn-retry" @click="retryPuzzle">
            🔄 Retry
          </button>
          <button class="btn btn-back" @click="backToSelection">
            ← Back
          </button>
        </div>
      </div>
    </div>

    <!-- Win Screen -->
    <div v-else-if="gameState === 'won'" class="win-screen">
      <div class="win-content">
        <h2>🎉 Congratulations! 🎉</h2>
        <p class="moves-info">You completed it in {{ moves }} moves!</p>
        <div class="score-display">
          <div class="score-item">
            <span class="score-num">{{ calculateScore() }}</span>
            <span class="score-label">Points</span>
          </div>
        </div>

        <div class="historical-fact">
          <h3>📚 Did You Know?</h3>
          <p>{{ currentFigure.fact }}</p>
        </div>

        <div class="buttons-group">
          <button class="btn btn-next" @click="nextPuzzle">
            → Next Figure
          </button>
          <button class="btn btn-retry" @click="retryPuzzle">
            🔄 Retry This One
          </button>
          <button class="btn btn-back" @click="backToSelection">
            ← Choose Another
          </button>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      gameState: 'selection', // selection, playing, won
      puzzleBoard: [],
      emptyIndex: 8,
      moves: 0,
      currentFigureIndex: 0,
      historicalFigures: [
        {
          name: 'King Kigeli IV',
          title: 'Rwandan Monarch',
          fact: 'King Kigeli IV reigned during a pivotal period in Rwandan history. He worked to modernize Rwanda and maintain its independence during the colonial period. His legacy continues to inspire Rwandans about national pride and leadership.'
        },
        {
          name: 'Grégoire Kayibanda',
          title: 'First President of Rwanda',
          fact: 'Grégoire Kayibanda was Rwanda\'s first president after independence in 1962. He played a crucial role in leading the nation toward independence and establishing democratic institutions during the early years of the Rwandan state.'
        },
        {
          name: 'Juvénal Habyarimana',
          title: 'Military Leader & President',
          fact: 'Juvénal Habyarimana led Rwanda from 1973 to 1994. He implemented various development projects and worked to establish Rwanda as an important player in regional politics during the Cold War era.'
        },
        {
          name: 'Paul Kagame',
          title: 'Current President',
          fact: 'Paul Kagame has been instrumental in Rwanda\'s recovery and development since 1994. Under his leadership, Rwanda has become known as one of Africa\'s fastest-growing economies and a model for post-conflict reconstruction.'
        },
        {
          name: 'Jeanne d\'Arc Mujawamariya',
          title: 'Human Rights Activist',
          fact: 'Jeanne d\'Arc Mujawamariya is a pioneering human rights activist from Rwanda who has dedicated her life to promoting peace, reconciliation, and justice. Her work exemplifies the power of ordinary citizens to create extraordinary change.'
        },
        {
          name: 'Dian Fossey',
          title: 'Primatologist & Conservationist',
          fact: 'Although American, Dian Fossey conducted groundbreaking research on mountain gorillas in Rwanda\'s Virunga Mountains. Her work revolutionized our understanding of primates and established Rwanda as a world center for gorilla conservation.'
        },
        {
          name: 'Rigoberta Menchú',
          title: 'Peace Advocate',
          fact: 'While from Guatemala, Rigoberta Menchú\'s advocacy for indigenous rights and peace has parallels in Rwanda\'s own journey toward reconciliation and the recognition of diverse communities\' contributions to national healing.'
        },
        {
          name: 'Alois Mutabazi',
          title: 'Independence Hero',
          fact: 'Alois Mutabazi was a key figure in Rwanda\'s independence movement. He fought for Rwandan sovereignty and is remembered as a dedicated patriot who believed in a unified and prosperous Rwanda for all its people.'
        },
        {
          name: 'Saint Josaphat Mukama',
          title: 'Religious Leader & Martyr',
          fact: 'Saint Josaphat was a religious leader who promoted peace and unity in Rwanda. His commitment to faith and reconciliation continues to inspire many Rwandans and remains relevant to the nation\'s healing journey.'
        },
        {
          name: 'Rwanda\'s Youth',
          title: 'Future Leaders',
          fact: 'The young generation of Rwanda represents hope for the future. They are innovative, tech-savvy, and committed to building a prosperous and united nation. Education and critical thinking are empowering today\'s youth to lead Rwanda forward.'
        }
      ]
    }
  },
  computed: {
    currentFigure() {
      return this.historicalFigures[this.currentFigureIndex]
    }
  },
  methods: {
    startGame(index) {
      this.currentFigureIndex = index
      this.initializePuzzle()
      this.gameState = 'playing'
    },
    initializePuzzle() {
      // Create initial puzzle with pieces 0-7 and empty slot (8)
      this.puzzleBoard = Array.from({ length: 9 }, (_, i) => (i === 8 ? null : i))
      this.emptyIndex = 8
      this.moves = 0
      
      // Shuffle the puzzle
      this.shufflePuzzle()
    },
    shufflePuzzle() {
      // Perform random valid moves to shuffle
      const shuffleCount = 100
      for (let i = 0; i < shuffleCount; i++) {
        const validMoves = this.getValidMoves()
        if (validMoves.length > 0) {
          const randomMove = validMoves[Math.floor(Math.random() * validMoves.length)]
          this.swapPieces(this.emptyIndex, randomMove)
        }
      }
      this.moves = 0 // Reset moves counter after shuffling
    },
    getValidMoves() {
      const validMoves = []
      const row = Math.floor(this.emptyIndex / 3)
      const col = this.emptyIndex % 3

      // Check up
      if (row > 0) validMoves.push(this.emptyIndex - 3)
      // Check down
      if (row < 2) validMoves.push(this.emptyIndex + 3)
      // Check left
      if (col > 0) validMoves.push(this.emptyIndex - 1)
      // Check right
      if (col < 2) validMoves.push(this.emptyIndex + 1)

      return validMoves
    },
    movePiece(index) {
      const validMoves = this.getValidMoves()
      if (validMoves.includes(index)) {
        this.swapPieces(this.emptyIndex, index)
        this.moves++
        this.checkWinCondition()
      }
    },
    swapPieces(index1, index2) {
      [this.puzzleBoard[index1], this.puzzleBoard[index2]] = [
        this.puzzleBoard[index2],
        this.puzzleBoard[index1]
      ]
      this.emptyIndex = index2
    },
    checkWinCondition() {
      const isWon = this.puzzleBoard.every((piece, index) => {
        return index === 8 ? piece === null : piece === index
      })

      if (isWon) {
        this.gameState = 'won'
      }
    },
    calculateScore() {
      // Base score of 1000, minus 10 points per move
      return Math.max(100, 1000 - this.moves * 10)
    },
    getPiecePosition(pieceNumber) {
      const row = Math.floor(pieceNumber / 3)
      const col = pieceNumber % 3
      return `${col * 100}px ${row * 100}px`
    },
    retryPuzzle() {
      this.initializePuzzle()
      this.gameState = 'playing'
    },
    nextPuzzle() {
      const nextIndex = (this.currentFigureIndex + 1) % this.historicalFigures.length
      this.startGame(nextIndex)
    },
    backToSelection() {
      this.gameState = 'selection'
      this.moves = 0
    }
  }
}
</script>

<style scoped>
.puzzle-container {
  width: 100%;
  max-width: 900px;
  animation: fadeIn 0.5s ease-out;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* Level Selection */
.level-selection {
  background: white;
  border-radius: 20px;
  padding: 40px 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.level-selection h2 {
  text-align: center;
  color: #333;
  margin-bottom: 30px;
  font-size: 2rem;
}

.figures-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
  gap: 20px;
}

.figure-card {
  cursor: pointer;
  border-radius: 15px;
  overflow: hidden;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  background: white;
}

.figure-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 25px rgba(0, 0, 0, 0.15);
}

.figure-card img {
  width: 100%;
  height: 200px;
  object-fit: cover;
}

.figure-info {
  padding: 15px;
  text-align: center;
}

.figure-info h3 {
  color: #333;
  margin-bottom: 5px;
  font-size: 1rem;
}

.figure-info p {
  color: #666;
  font-size: 0.85rem;
}

/* Game Section */
.game-section {
  background: white;
  border-radius: 20px;
  padding: 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
}

.game-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  flex-wrap: wrap;
  gap: 20px;
}

.info-box {
  flex: 1;
  min-width: 200px;
}

.info-box h2 {
  color: #333;
  margin: 0 0 5px 0;
}

.figure-title {
  color: #667eea;
  font-size: 0.9rem;
  margin: 0;
  font-weight: 600;
}

.score-box {
  display: flex;
  gap: 20px;
}

.score {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  padding: 15px 25px;
  border-radius: 10px;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.score-label {
  font-size: 0.85rem;
  opacity: 0.9;
}

.score-value {
  font-size: 1.8rem;
  font-weight: bold;
}

.game-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 30px;
}

/* Puzzle Board */
.puzzle-board {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 8px;
  background: #f5f5f5;
  padding: 15px;
  border-radius: 15px;
  width: 100%;
  max-width: 350px;
  aspect-ratio: 1;
}

.puzzle-slot {
  background: white;
  border-radius: 10px;
  cursor: pointer;
  position: relative;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  transition: all 0.2s ease;
}

.puzzle-slot:hover:not(.empty) {
  transform: scale(1.02);
  box-shadow: 0 4px 12px rgba(102, 126, 234, 0.3);
}

.puzzle-slot.empty {
  background: linear-gradient(135deg, #e0e7ff 0%, #e9d5ff 100%);
  cursor: default;
}

.puzzle-piece {
  width: 100%;
  height: 100%;
  position: relative;
}

.piece-image {
  width: 100%;
  height: 100%;
  background-repeat: no-repeat;
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.piece-number {
  position: absolute;
  background: rgba(0, 0, 0, 0.6);
  color: white;
  width: 28px;
  height: 28px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-weight: bold;
  font-size: 0.9rem;
  bottom: 5px;
  right: 5px;
}

/* Game Controls */
.game-controls {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  justify-content: center;
}

/* Win Screen */
.win-screen {
  background: white;
  border-radius: 20px;
  padding: 50px 30px;
  box-shadow: 0 10px 40px rgba(0, 0, 0, 0.2);
  text-align: center;
}

.win-content h2 {
  font-size: 2.5rem;
  color: #333;
  margin-bottom: 10px;
  animation: bounce 0.6s ease;
}

@keyframes bounce {
  0%, 100% { transform: translateY(0); }
  50% { transform: translateY(-20px); }
}

.moves-info {
  font-size: 1.1rem;
  color: #666;
  margin-bottom: 20px;
}

.score-display {
  display: flex;
  justify-content: center;
  gap: 30px;
  margin: 30px 0;
}

.score-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.score-num {
  font-size: 2.5rem;
  font-weight: bold;
  color: #667eea;
}

.score-label {
  color: #666;
  font-size: 0.9rem;
  margin-top: 5px;
}

.historical-fact {
  background: linear-gradient(135deg, #fef3c7 0%, #fecaca 100%);
  border-left: 4px solid #f59e0b;
  padding: 20px;
  border-radius: 10px;
  margin: 30px 0;
  text-align: left;
}

.historical-fact h3 {
  color: #92400e;
  margin-bottom: 10px;
}

.historical-fact p {
  color: #78350f;
  line-height: 1.6;
}

.buttons-group {
  display: flex;
  gap: 15px;
  flex-wrap: wrap;
  justify-content: center;
  margin-top: 30px;
}

/* Buttons */
.btn {
  padding: 12px 24px;
  border: none;
  border-radius: 10px;
  font-size: 1rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.3s ease;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.btn-next {
  background: linear-gradient(135deg, #10b981 0%, #059669 100%);
  color: white;
}

.btn-next:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(16, 185, 129, 0.4);
}

.btn-retry {
  background: linear-gradient(135deg, #f59e0b 0%, #d97706 100%);
  color: white;
}

.btn-retry:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(245, 158, 11, 0.4);
}

.btn-back {
  background: linear-gradient(135deg, #6b7280 0%, #4b5563 100%);
  color: white;
}

.btn-back:hover {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(107, 114, 128, 0.4);
}

/* Responsive Design */
@media (max-width: 768px) {
  .game-section {
    padding: 20px;
  }

  .game-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .puzzle-board {
    max-width: 100%;
  }

  .figures-grid {
    grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  }

  .level-selection {
    padding: 20px;
  }

  .level-selection h2 {
    font-size: 1.5rem;
  }

  .win-content h2 {
    font-size: 2rem;
  }
}
</style>
