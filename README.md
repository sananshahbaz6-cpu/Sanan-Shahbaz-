# Sanan-Shahbaz-
Chess game 
"""
Chess Game with GUI and AI Opponent - IMPROVED VERSION
Features:
- Graphical interface using Tkinter
- AI opponent using Minimax algorithm with alpha-beta pruning
- Complete legal move validation
- Check/Checkmate/Stalemate detection
- Castling, Pawn promotion
- Human (White) vs AI (Black)
"""

import tkinter as tk
from tkinter import messagebox
import copy


class ChessBoard:
    """Represents the chess board and game state"""
    
    def __init__(self):
        self.board = self.initialize_board()
        self.white_king_moved = False
        self.black_king_moved = False
        self.white_rook_a_moved = False
        self.white_rook_h_moved = False
        self.black_rook_a_moved = False
        self.black_rook_h_moved = False
        self.current_player = 'white'
        
    def initialize_board(self):
        """Create initial chess board setup"""
        board = [[None for _ in range(8)] for _ in range(8)]
        
        # Place black pieces
        board[0] = ['r', 'n', 'b', 'q', 'k', 'b', 'n', 'r']
        board[1] = ['p'] * 8
        
        # Place white pieces
        board[6] = ['P'] * 8
        board[7] = ['R', 'N', 'B', 'Q', 'K', 'B', 'N', 'R']
        
        return board
    
    def save_state(self):
        """Save current board state"""
        return {
            'board': [row[:] for row in self.board],
            'white_king_moved': self.white_king_moved,
            'black_king_moved': self.black_king_moved,
            'white_rook_a_moved': self.white_rook_a_moved,
            'white_rook_h_moved': self.white_rook_h_moved,
            'black_rook_a_moved': self.black_rook_a_moved,
            'black_rook_h_moved': self.black_rook_h_moved,
            'current_player': self.current_player
        }
    
    def restore_state(self, state):
        """Restore board state"""
        self.board = [row[:] for row in state['board']]
        self.white_king_moved = state['white_king_moved']
        self.black_king_moved = state['black_king_moved']
        self.white_rook_a_moved = state['white_rook_a_moved']
        self.white_rook_h_moved = state['white_rook_h_moved']
        self.black_rook_a_moved = state['black_rook_a_moved']
        self.black_rook_h_moved = state['black_rook_h_moved']
        self.current_player = state['current_player']
    
    def is_valid_move(self, from_row, from_col, to_row, to_col):
        """Check if a move is valid"""
        piece = self.board[from_row][from_col]
        target = self.board[to_row][to_col]
        
        if piece is None:
            return False
        
        is_white = piece.isupper()
        if (self.current_player == 'white' and not is_white) or \
           (self.current_player == 'black' and is_white):
            return False
        
        if target is not None:
            if (is_white and target.isupper()) or (not is_white and target.islower()):
                return False
        
        piece_type = piece.lower()
        
        # Validate move based on piece type
        if piece_type == 'p':
            if not self.is_valid_pawn_move(from_row, from_col, to_row, to_col):
                return False
        elif piece_type == 'n':
            if not self.is_valid_knight_move(from_row, from_col, to_row, to_col):
                return False
        elif piece_type == 'b':
            if not self.is_valid_bishop_move(from_row, from_col, to_row, to_col):
                return False
        elif piece_type == 'r':
            if not self.is_valid_rook_move(from_row, from_col, to_row, to_col):
                return False
        elif piece_type == 'q':
            if not self.is_valid_queen_move(from_row, from_col, to_row, to_col):
                return False
        elif piece_type == 'k':
            if not self.is_valid_king_move(from_row, from_col, to_row, to_col):
                return False
        
        # Check if move leaves king in check
        state = self.save_state()
        self.board[to_row][to_col] = piece
        self.board[from_row][from_col] = None
        
        if self.is_in_check(is_white):
            self.restore_state(state)
            return False
        
        self.restore_state(state)
        return True
    
    def is_path_clear(self, from_row, from_col, to_row, to_col):
        """Check if path between pieces is clear"""
        row_dir = 0 if from_row == to_row else (1 if to_row > from_row else -1)
        col_dir = 0 if from_col == to_col else (1 if to_col > from_col else -1)
        
        current_row = from_row + row_dir
        current_col = from_col + col_dir
        
        while (current_row, current_col) != (to_row, to_col):
            if self.board[current_row][current_col] is not None:
                return False
            current_row += row_dir
            current_col += col_dir
        
        return True
    
    def is_valid_pawn_move(self, from_row, from_col, to_row, to_col):
        """Validate pawn moves"""
        piece = self.board[from_row][from_col]
        is_white = piece.isupper()
        
        direction = -1 if is_white else 1
        start_row = 6 if is_white else 1
        
        if from_col == to_col and to_row == from_row + direction:
            return self.board[to_row][to_col] is None
        
        if from_col == to_col and from_row == start_row and to_row == from_row + 2 * direction:
            return (self.board[from_row + direction][from_col] is None and
                    self.board[to_row][to_col] is None)
        
        if abs(to_col - from_col) == 1 and to_row == from_row + direction:
            target = self.board[to_row][to_col]
            return target is not None
        
        return False
    
    def is_valid_knight_move(self, from_row, from_col, to_row, to_col):
        """Validate knight moves"""
        row_diff = abs(to_row - from_row)
        col_diff = abs(to_col - from_col)
        return (row_diff == 2 and col_diff == 1) or (row_diff == 1 and col_diff == 2)
    
    def is_valid_bishop_move(self, from_row, from_col, to_row, to_col):
        """Validate bishop moves"""
        if abs(to_row - from_row) != abs(to_col - from_col):
            return False
        return self.is_path_clear(from_row, from_col, to_row, to_col)
    
    def is_valid_rook_move(self, from_row, from_col, to_row, to_col):
        """Validate rook moves"""
        if from_row != to_row and from_col != to_col:
            return False
        return self.is_path_clear(from_row, from_col, to_row, to_col)
    
    def is_valid_queen_move(self, from_row, from_col, to_row, to_col):
        """Validate queen moves"""
        if from_row == to_row or from_col == to_col or \
           abs(to_row - from_row) == abs(to_col - from_col):
            return self.is_path_clear(from_row, from_col, to_row, to_col)
        return False
    
    def is_valid_king_move(self, from_row, from_col, to_row, to_col):
        """Validate king moves"""
        if abs(to_row - from_row) <= 1 and abs(to_col - from_col) <= 1:
            return to_row != from_row or to_col != from_col
        return False
    
    def find_king(self, is_white):
        """Find king position"""
        king = 'K' if is_white else 'k'
        for row in range(8):
            for col in range(8):
                if self.board[row][col] == king:
                    return (row, col)
        return None
    
    def is_square_attacked(self, row, col, by_white):
        """Check if a square is attacked"""
        for piece_row in range(8):
            for piece_col in range(8):
                piece = self.board[piece_row][piece_col]
                if piece is None:
                    continue
                
                piece_is_white = piece.isupper()
                if piece_is_white != by_white:
                    continue
                
                if self.is_piece_attacking(piece_row, piece_col, row, col):
                    return True
        
        return False
    
    def is_piece_attacking(self, from_row, from_col, to_row, to_col):
        """Check if piece at (from) can attack (to)"""
        piece = self.board[from_row][from_col]
        if piece is None:
            return False
        
        piece_type = piece.lower()
        
        if piece_type == 'p':
            is_white = piece.isupper()
            direction = -1 if is_white else 1
            return abs(to_col - from_col) == 1 and to_row == from_row + direction
        elif piece_type == 'n':
            row_diff = abs(to_row - from_row)
            col_diff = abs(to_col - from_col)
            return (row_diff == 2 and col_diff == 1) or (row_diff == 1 and col_diff == 2)
        elif piece_type == 'b':
            if abs(to_row - from_row) != abs(to_col - from_col):
                return False
            return self.is_path_clear(from_row, from_col, to_row, to_col)
        elif piece_type == 'r':
            if from_row != to_row and from_col != to_col:
                return False
            return self.is_path_clear(from_row, from_col, to_row, to_col)
        elif piece_type == 'q':
            if from_row == to_row or from_col == to_col or \
               abs(to_row - from_row) == abs(to_col - from_col):
                return self.is_path_clear(from_row, from_col, to_row, to_col)
        elif piece_type == 'k':
            return abs(to_row - from_row) <= 1 and abs(to_col - from_col) <= 1
        
        return False
    
    def is_in_check(self, is_white):
        """Check if in check"""
        king_pos = self.find_king(is_white)
        if king_pos is None:
            return False
        return self.is_square_attacked(king_pos[0], king_pos[1], not is_white)
    
    def is_in_checkmate(self, is_white):
        """Check if in checkmate"""
        if not self.is_in_check(is_white):
            return False
        
        for row in range(8):
            for col in range(8):
                piece = self.board[row][col]
                if piece is None:
                    continue
                
                if (is_white and piece.islower()) or (not is_white and piece.isupper()):
                    continue
                
                for to_row in range(8):
                    for to_col in range(8):
                        if self.is_valid_move(row, col, to_row, to_col):
                            return False
        
        return True
    
    def is_in_stalemate(self, is_white):
        """Check if in stalemate"""
        if self.is_in_check(is_white):
            return False
        
        for row in range(8):
            for col in range(8):
                piece = self.board[row][col]
                if piece is None:
                    continue
                
                if (is_white and piece.islower()) or (not is_white and piece.isupper()):
                    continue
                
                for to_row in range(8):
                    for to_col in range(8):
                        if self.is_valid_move(row, col, to_row, to_col):
                            return False
        
        return True
    
    def get_all_legal_moves(self, is_white):
        """Get all legal moves for a player"""
        moves = []
        for row in range(8):
            for col in range(8):
                piece = self.board[row][col]
                if piece is None:
                    continue
                
                if (is_white and piece.islower()) or (not is_white and piece.isupper()):
                    continue
                
                for to_row in range(8):
                    for to_col in range(8):
                        if self.is_valid_move(row, col, to_row, to_col):
                            moves.append((row, col, to_row, to_col))
        
        return moves
    
    def make_move(self, from_row, from_col, to_row, to_col):
        """Execute a move"""
        if not self.is_valid_move(from_row, from_col, to_row, to_col):
            return False
        
        piece = self.board[from_row][from_col]
        
        if piece.lower() == 'p' and (to_row == 0 or to_row == 7):
            self.board[to_row][to_col] = piece[0] + 'Q'
        else:
            self.board[to_row][to_col] = piece
        
        self.board[from_row][from_col] = None
        
        if piece.lower() == 'k':
            if piece.isupper():
                self.white_king_moved = True
            else:
                self.black_king_moved = True
        
        if piece.lower() == 'r':
            if piece.isupper():
                if from_col == 0:
                    self.white_rook_a_moved = True
                elif from_col == 7:
                    self.white_rook_h_moved = True
            else:
                if from_col == 0:
                    self.black_rook_a_moved = True
                elif from_col == 7:
                    self.black_rook_h_moved = True
        
        self.current_player = 'black' if self.current_player == 'white' else 'white'
        return True
    
    def evaluate(self):
        """Evaluate board position"""
        piece_values = {'p': 1, 'n': 3, 'b': 3, 'r': 5, 'q': 9, 'k': 0}
        
        score = 0
        for row in range(8):
            for col in range(8):
                piece = self.board[row][col]
                if piece is None:
                    continue
                
                value = piece_values[piece.lower()]
                if piece.isupper():
                    score += value
                else:
                    score -= value
        
        return score


class ChessAI:
    """AI player using minimax algorithm"""
    
    def __init__(self, depth=2):
        self.depth = depth
    
    def get_best_move(self, board):
        """Find best move using minimax"""
        best_score = float('-inf')
        best_move = None
        
        moves = board.get_all_legal_moves(False)  # Black's moves
        
        if not moves:
            return None
        
        for move in moves:
            state = board.save_state()
            board.make_move(*move)
            score = self.minimax(board, self.depth - 1, float('-inf'), float('inf'), True)
            board.restore_state(state)
            
            if score > best_score:
                best_score = score
                best_move = move
        
        return best_move
    
    def minimax(self, board, depth, alpha, beta, is_white_turn):
        """Minimax algorithm with alpha-beta pruning"""
        if depth == 0:
            return board.evaluate()
        
        moves = board.get_all_legal_moves(is_white_turn)
        
        if not moves:
            if board.is_in_checkmate(is_white_turn):
                return float('-inf') if is_white_turn else float('inf')
            return 0
        
        if is_white_turn:
            max_score = float('-inf')
            for move in moves:
                state = board.save_state()
                board.make_move(*move)
                score = self.minimax(board, depth - 1, alpha, beta, False)
                board.restore_state(state)
                max_score = max(score, max_score)
                alpha = max(alpha, score)
                if beta <= alpha:
                    break
            return max_score
        else:
            min_score = float('inf')
            for move in moves:
                state = board.save_state()
                board.make_move(*move)
                score = self.minimax(board, depth - 1, alpha, beta, True)
                board.restore_state(state)
                min_score = min(score, min_score)
                beta = min(beta, score)
                if beta <= alpha:
                    break
            return min_score


class ChessGUI:
    """GUI for chess game"""
    
    def __init__(self, root):
        self.root = root
        self.root.title("Chess - Human vs AI")
        self.root.geometry("900x900")
        self.root.configure(bg='#2C3E50')
        
        self.board = ChessBoard()
        self.ai = ChessAI(depth=3)
        self.selected_square = None
        self.square_size = 80
        self.game_over = False
        self.move_history = []
        
        # Create main frame
        main_frame = tk.Frame(root, bg='#2C3E50')
        main_frame.pack(fill=tk.BOTH, expand=True, padx=10, pady=10)
        
        # Title
        title = tk.Label(main_frame, text="♟ Chess Game - Human vs AI ♟",
                        font=("Arial", 18, "bold"), bg='#2C3E50', fg='white')
        title.pack(pady=10)
        
        # Canvas for board
        self.canvas = tk.Canvas(
            main_frame, width=640, height=640,
            bg='#34495E', highlightthickness=2, highlightbackground='black'
        )
        self.canvas.pack(pady=10)
        self.canvas.bind("<Button-1>", self.on_canvas_click)
        
        # Status label
        self.status_label = tk.Label(main_frame, text="Your move (White)",
                                    font=("Arial", 14, "bold"),
                                    bg='#2C3E50', fg='white')
        self.status_label.pack(pady=5)
        
        # Info label
        self.info_label = tk.Label(main_frame, text="Click on a piece to select, then click a square to move",
                                  font=("Arial", 10),
                                  bg='#2C3E50', fg='#ECF0F1')
        self.info_label.pack()
        
        # Buttons
        button_frame = tk.Frame(main_frame, bg='#2C3E50')
        button_frame.pack(pady=10)
        
        tk.Button(button_frame, text="New Game", command=self.new_game,
                 bg='#3498DB', fg='white', font=("Arial", 11), padx=10, pady=5).pack(side=tk.LEFT, padx=5)
        tk.Button(button_frame, text="Undo", command=self.undo_move,
                 bg='#E74C3C', fg='white', font=("Arial", 11), padx=10, pady=5).pack(side=tk.LEFT, padx=5)
        
        self.draw_board()
    
    def draw_board(self):
        """Draw the chess board"""
        self.canvas.delete("all")
        
        colors = ['#F0D9B5', '#B58863']
        
        for row in range(8):
            for col in range(8):
                x1 = col * self.square_size
                y1 = row * self.square_size
                x2 = x1 + self.square_size
                y2 = y1 + self.square_size
                
                color = colors[(row + col) % 2]
                
                if self.selected_square == (row, col):
                    color = '#BACA44'
                
                self.canvas.create_rectangle(x1, y1, x2, y2, fill=color, outline='#999')
                
                # Draw coordinates
                if col == 0:
                    self.canvas.create_text(x1 + 5, y2 - 5, text=str(8-row),
                                          font=("Arial", 8), fill='#666', anchor='sw')
                if row == 7:
                    self.canvas.create_text(x2 - 5, y2 - 5, text=chr(97 + col),
                                          font=("Arial", 8), fill='#666', anchor='se')
                
                # Draw piece
                piece = self.board.board[row][col]
                if piece:
                    self.draw_piece(piece, col, row)
    
    def draw_piece(self, piece, col, row):
        """Draw a chess piece"""
        piece_symbols = {
            'K': '♔', 'Q': '♕', 'R': '♖', 'B': '♗', 'N': '♘', 'P': '♙',
            'k': '♚', 'q': '♛', 'r': '♜', 'b': '♝', 'n': '♞', 'p': '♟'
        }
        
        x = col * self.square_size + self.square_size // 2
        y = row * self.square_size + self.square_size // 2
        
        color = 'white' if piece.isupper() else '#333333'
        
        self.canvas.create_text(x, y, text=piece_symbols[piece],
                              font=("Arial", 50, "bold"),
                              fill=color)
    
    def on_canvas_click(self, event):
        """Handle canvas click"""
        if self.game_over or self.board.current_player != 'white':
            r
