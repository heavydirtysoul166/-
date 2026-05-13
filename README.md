# Random Task Generator — Генератор случайных задач

**Автор:** Распопов Платон Михайлович
**Дата сдачи:** 13.05.2026

---

## Описание программы

**Random Task Generator** — это графическое приложение (GUI) на Python, которое помогает генерировать случайные задачи для учёбы, спорта и работы.

### Возможности программы:

- 🎲 Генерация случайной задачи из предопределённого списка
- 📋 История всех сгенерированных задач
- 🔍 Фильтрация по типу задачи (учеба, спорт, работа)
- ➕ Добавление новых задач в список
- 💾 Автоматическое сохранение истории в JSON-файл
- 🔄 Загрузка истории при запуске

---

## Требования для запуска

- **Python 3.10** или выше
- Дополнительные библиотеки не требуются (используется только `tkinter` и стандартные модули)

---

## Полный код программы

### Файл `random_task_generator.py`

```python
import json
import os
import random
import tkinter as tk
from tkinter import ttk, messagebox
from datetime import datetime


class Task:
    """Модель задачи"""
    
    def __init__(self, name, task_type):
        self.name = name.strip()
        self.task_type = task_type  # "учеба", "спорт", "работа"
        self.created_at = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    
    def to_dict(self):
        return {
            "name": self.name,
            "type": self.task_type,
            "created_at": self.created_at
        }
    
    @classmethod
    def from_dict(cls, data):
        task = cls(data["name"], data["type"])
        task.created_at = data.get("created_at", "")
        return task
    
    def __str__(self):
        return f"[{self.task_type.upper()}] {self.name} ({self.created_at})"


class TaskManager:
    """Управление задачами и историей"""
    
    # Предопределённые задачи
    DEFAULT_TASKS = [
        ("Прочитать статью по Python", "учеба"),
        ("Посмотреть лекцию", "учеба"),
        ("Решить 10 задач", "учеба"),
        ("Написать конспект", "учеба"),
        ("Сделать зарядку", "спорт"),
        ("Пробежка 3 км", "спорт"),
        ("Отжимания 20 раз", "спорт"),
        ("Планка 1 минута", "спорт"),
        ("Составить отчёт", "работа"),
        ("Ответить на письма", "работа"),
        ("Провести встречу", "работа"),
        ("Сделать бэкап", "работа"),
    ]
    
    def __init__(self, data_file="history.json"):
        self.data_file = data_file
        self.tasks = []  # Список Task
        self.history = []  # История сгенерированных Task
        self.load_data()
    
    def load_data(self):
        """Загружает данные из JSON"""
        # Загружаем предопределённые задачи
        for name, task_type in self.DEFAULT_TASKS:
            self.tasks.append(Task(name, task_type))
        
        # Загружаем историю из файла
        if os.path.exists(self.data_file):
            try:
                with open(self.data_file, "r", encoding="utf-8") as f:
                    data = json.load(f)
                    for task_data in data.get("history", []):
                        self.history.append(Task.from_dict(task_data))
            except Exception as e:
                print(f"Ошибка загрузки: {e}")
    
    def save_history(self):
        """Сохраняет историю в JSON"""
        try:
            with open(self.data_file, "w", encoding="utf-8") as f:
                json.dump({
                    "history": [task.to_dict() for task in self.history]
                }, f, ensure_ascii=False, indent=2)
        except Exception as e:
            print(f"Ошибка сохранения: {e}")
    
    def add_task(self, name, task_type):
        """Добавляет новую задачу"""
        if not name or not name.strip():
            raise ValueError("Название задачи не может быть пустым")
        task = Task(name, task_type)
        self.tasks.append(task)
        return task
    
    def generate_random_task(self):
        """Генерирует случайную задачу"""
        if not self.tasks:
            raise ValueError("Нет доступных задач")
        task = random.choice(self.tasks)
        # Сохраняем копию в историю
        history_task = Task(task.name, task.task_type)
        self.history.append(history_task)
        self.save_history()
        return task
    
    def get_tasks_by_type(self, task_type):
        """Возвращает задачи определённого типа"""
        if task_type == "все":
            return self.tasks
        return [t for t in self.tasks if t.task_type == task_type]
    
    def get_history_by_type(self, task_type):
        """Возвращает историю с фильтрацией по типу"""
        if task_type == "все":
            return self.history
        return [t for t in self.history if t.task_type == task_type]
    
    def clear_history(self):
        """Очищает историю"""
        self.history.clear()
        self.save_history()


class TaskGeneratorGUI:
    """Графический интерфейс"""
    
    def __init__(self, root):
        self.root = root
        self.root.title("Random Task Generator")
        self.root.geometry("700x550")
        self.root.resizable(True, True)
        
        # Цветовая схема
        self.colors = {
            "bg": "#2C3E50",
            "fg": "#ECF0F1",
            "accent": "#E74C3C",
            "button": "#3498DB",
            "success": "#27AE60",
            "history_bg": "#34495E"
        }
        
        self.root.configure(bg=self.colors["bg"])
        
        # Менеджер задач
        self.manager = TaskManager()
        
        # Текущая сгенерированная задача
        self.current_task = None
        
        # Переменные для фильтрации
        self.filter_var = tk.StringVar(value="все")
        
        self.setup_ui()
        self.update_history_display()
    
    def setup_ui(self):
        """Настройка интерфейса"""
        # Главный контейнер
        main_frame = tk.Frame(self.root, bg=self.colors["bg"])
        main_frame.pack(fill=tk.BOTH, expand=True, padx=20, pady=20)
        
        # ========== Заголовок ==========
        title_label = tk.Label(
            main_frame,
            text="🎲 ГЕНЕРАТОР СЛУЧАЙНЫХ ЗАДАЧ",
            font=("Arial", 18, "bold"),
            bg=self.colors["bg"],
            fg=self.colors["fg"]
        )
        title_label.pack(pady=(0, 20))
        
        # ========== Область текущей задачи ==========
        task_frame = tk.Frame(
            main_frame,
            bg=self.colors["accent"],
            relief=tk.RAISED,
            bd=2
        )
        task_frame.pack(fill=tk.X, pady=(0, 20))
        
        self.current_task_label = tk.Label(
            task_frame,
            text="Нажмите кнопку, чтобы получить задачу",
            font=("Arial", 14),
            bg=self.colors["accent"],
            fg="white",
            wraplength=600,
            pady=30
        )
        self.current_task_label.pack(fill=tk.X)
        
        # ========== Кнопка генерации ==========
        generate_btn = tk.Button(
            main_frame,
            text="🎲 СГЕНЕРИРОВАТЬ ЗАДАЧУ",
            font=("Arial", 14, "bold"),
            bg=self.colors["button"],
            fg="white",
            activebackground="#2980B9",
            activeforeground="white",
            cursor="hand2",
            command=self.generate_task
        )
        generate_btn.pack(fill=tk.X, pady=(0, 20))
        
        # ========== Панель добавления задачи ==========
        add_frame = tk.LabelFrame(
            main_frame,
            text="➕ Добавить новую задачу",
            font=("Arial", 10, "bold"),
            bg=self.colors["bg"],
            fg=self.colors["fg"],
            relief=tk.GROOVE
        )
        add_frame.pack(fill=tk.X, pady=(0, 20))
        
        # Поле ввода
        name_frame = tk.Frame(add_frame, bg=self.colors["bg"])
        name_frame.pack(fill=tk.X, padx=10, pady=10)
        
        tk.Label(
            name_frame,
            text="Название:",
            font=("Arial", 10),
            bg=self.colors["bg"],
            fg=self.colors["fg"]
        ).pack(side=tk.LEFT, padx=(0, 10))
        
        self.task_name_entry = tk.Entry(
            name_frame,
            font=("Arial", 10),
            width=40
        )
        self.task_name_entry.pack(side=tk.LEFT, fill=tk.X, expand=True)
        
        # Выбор типа
        type_frame = tk.Frame(add_frame, bg=self.colors["bg"])
        type_frame.pack(fill=tk.X, padx=10, pady=(0, 10))
        
        tk.Label(
            type_frame,
            text="Тип:",
            font=("Arial", 10),
            bg=self.colors["bg"],
            fg=self.colors["fg"]
        ).pack(side=tk.LEFT, padx=(0, 10))
        
        self.task_type_var = tk.StringVar(value="учеба")
        type_options = ["учеба", "спорт", "работа"]
        type_menu = ttk.Combobox(
            type_frame,
            textvariable=self.task_type_var,
            values=type_options,
            state="readonly",
            width=15
        )
        type_menu.pack(side=tk.LEFT)
        
        add_btn = tk.Button(
            add_frame,
            text="Добавить",
            font=("Arial", 10),
            bg=self.colors["success"],
            fg="white",
            cursor="hand2",
            command=self.add_task
        )
        add_btn.pack(pady=(0, 10))
        
        # ========== Фильтрация ==========
        filter_frame = tk.Frame(main_frame, bg=self.colors["bg"])
        filter_frame.pack(fill=tk.X, pady=(0, 10))
        
        tk.Label(
            filter_frame,
            text="🔍 Фильтр:",
            font=("Arial", 10, "bold"),
            bg=self.colors["bg"],
            fg=self.colors["fg"]
        ).pack(side=tk.LEFT, padx=(0, 10))
        
        filters = [("Все", "все"), ("📚 Учёба", "учеба"), ("🏃 Спорт", "спорт"), ("💼 Работа", "работа")]
        for text, value in filters:
            tk.Radiobutton(
                filter_frame,
                text=text,
                variable=self.filter_var,
                value=value,
                bg=self.colors["bg"],
                fg=self.colors["fg"],
                selectcolor=self.colors["bg"],
                activebackground=self.colors["bg"],
                activeforeground=self.colors["fg"],
                command=self.update_history_display
            ).pack(side=tk.LEFT, padx=(0, 15))
        
        # Кнопка очистки истории
        clear_btn = tk.Button(
            filter_frame,
            text="🗑 Очистить историю",
            font=("Arial", 9),
            bg="#E74C3C",
            fg="white",
            cursor="hand2",
            command=self.clear_history
        )
        clear_btn.pack(side=tk.RIGHT)
        
        # ========== История ==========
        history_frame = tk.LabelFrame(
            main_frame,
            text="📋 История задач",
            font=("Arial", 10, "bold"),
            bg=self.colors["bg"],
            fg=self.colors["fg"],
            relief=tk.GROOVE
        )
        history_frame.pack(fill=tk.BOTH, expand=True)
        
        # Список с прокруткой
        list_frame = tk.Frame(history_frame, bg=self.colors["bg"])
        list_frame.pack(fill=tk.BOTH, expand=True, padx=5, pady=5)
        
        scrollbar = tk.Scrollbar(list_frame)
        scrollbar.pack(side=tk.RIGHT, fill=tk.Y)
        
        self.history_listbox = tk.Listbox(
            list_frame,
            font=("Consolas", 10),
            bg=self.colors["history_bg"],
            fg=self.colors["fg"],
            yscrollcommand=scrollbar.set,
            height=12,
            selectbackground=self.colors["accent"]
        )
        self.history_listbox.pack(side=tk.LEFT, fill=tk.BOTH, expand=True)
        scrollbar.config(command=self.history_listbox.yview)
        
        # Статусная строка
        status_frame = tk.Frame(main_frame, bg=self.colors["bg"])
        status_frame.pack(fill=tk.X, pady=(10, 0))
        
        self.status_label = tk.Label(
            status_frame,
            text=f"Готово. Всего задач: {len(self.manager.tasks)}",
            font=("Arial", 9),
            bg=self.colors["bg"],
            fg=self.colors["fg"]
        )
        self.status_label.pack()
    
    def generate_task(self):
        """Генерация случайной задачи"""
        try:
            task = self.manager.generate_random_task()
            self.current_task = task
            
            # Отображаем задачу с эмодзи
            emoji = {"учеба": "📚", "спорт": "🏃", "работа": "💼"}
            self.current_task_label.config(
                text=f"{emoji.get(task.task_type, '🎯')} {task.name}\n\n[Тип: {task.task_type}]",
                font=("Arial", 14, "bold")
            )
            
            self.update_history_display()
            self.status_label.config(text=f"✅ Сгенерирована задача: {task.name}")
            
        except Exception as e:
            messagebox.showerror("Ошибка", str(e))
    
    def add_task(self):
        """Добавление новой задачи"""
        name = self.task_name_entry.get().strip()
        task_type = self.task_type_var.get()
        
        if not name:
            messagebox.showwarning("Предупреждение", "Название задачи не может быть пустым!")
            return
        
        try:
            task = self.manager.add_task(name, task_type)
            self.task_name_entry.delete(0, tk.END)
            self.status_label.config(text=f"✅ Добавлена задача: {task.name}")
            messagebox.showinfo("Успех", f"Задача '{task.name}' добавлена!")
        except ValueError as e:
            messagebox.showerror("Ошибка", str(e))
    
    def update_history_display(self):
        """Обновление отображения истории с учётом фильтра"""
        filter_type = self.filter_var.get()
        history = self.manager.get_history_by_type(filter_type)
        
        self.history_listbox.delete(0, tk.END)
        
        emoji = {"учеба": "📚", "спорт": "🏃", "работа": "💼"}
        
        if not history:
            self.history_listbox.insert(tk.END, "📭 Нет задач в истории")
        else:
            for i, task in enumerate(reversed(history), 1):
                display_text = f"{i:3}. {emoji.get(task.task_type, '•')} {task.name} [{task.task_type}]"
                self.history_listbox.insert(tk.END, display_text)
        
        total = len(self.manager.history)
        filtered = len(history)
        if filter_type == "все":
            self.status_label.config(text=f"📊 История: {total} записей")
        else:
            self.status_label.config(text=f"📊 Показано: {filtered} из {total} записей (фильтр: {filter_type})")
    
    def clear_history(self):
        """Очистка истории с подтверждением"""
        if messagebox.askyesno("Подтверждение", "Вы уверены, что хотите очистить всю историю?"):
            self.manager.clear_history()
            self.update_history_display()
            self.status_label.config(text="🗑 История очищена")
            self.current_task_label.config(text="Нажмите кнопку, чтобы получить задачу", font=("Arial", 14))


def main():
    root = tk.Tk()
    app = TaskGeneratorGUI(root)
    root.mainloop()


if __name__ == "__main__":
    main()
