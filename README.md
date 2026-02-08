import os
import asyncio
from dotenv import load_dotenv
from aiogram import Bot, Dispatcher, types, F, Router
from aiogram.filters import Command
from aiogram.types import InlineKeyboardButton, InlineKeyboardMarkup
from aiogram.fsm.context import FSMContext
from aiogram.fsm.state import StatesGroup, State
from flask import Flask
from threading import Thread

# ==== Flask Keep Alive для Replit ====
app = Flask(__name__)

@app.route('/')
def home():
    return "Bot is running!"

def run():
    app.run(host='0.0.0.0', port=3000)

def keep_alive():
    t = Thread(target=run)
    t.daemon = True
    t.start()

keep_alive()

# ==== Загрузка переменных окружения ====
load_dotenv()
BOT_TOKEN = os.getenv("BOT_TOKEN")
ADMIN_ID = os.getenv("ADMIN_ID")

if not BOT_TOKEN or not ADMIN_ID:
    raise ValueError("BOT_TOKEN или ADMIN_ID не найден в переменных окружения!")

ADMIN_ID = int(ADMIN_ID)

bot = Bot(token=BOT_TOKEN)
dp = Dispatcher()
router = Router()

# ==== Состояния FSM ====
class UserStates(StatesGroup):
    waiting_for_role = State()
    waiting_for_direction = State()
    waiting_for_name = State()
    waiting_for_report_absence = State()

# ==== Пример данных ====
STUDENT_DATA = {
    "electro": [
        "Durdiyev O'g'abek","Umaraliyev Sherbek","Ibragimov Ikrom",
        "Eshnayev Kamron","Xodjaqulova Diyora","Mamadaliyev Sanjarbek",
        "Mamatqulov Davron","Sayitqulov Nodirbek","Ne'matullayev Jasurbek",
        "Shermatov Dostonbek","Eshmurodov Ravshan","Egamov Alijon",
        "Abdusamadov Iqbolmirzo","Qalandarov Humoyun","Kenjayev Asilbek"
    ],
    "hvac": [
        "Javohir Gʻofurov","Orzumurodov Umidjon","Abdiyeva Zubayra",
        "Yunusbayev Mnajatdin","Qurbonov Ziyodullо","Jo'rayeva Munisa",
        "Joʻrayeva Manzura","Niyozaliyeva Gulnoza","Hamroqulova Guljamol",
        "Abdusaminov Vosid","Turdimurodov Sherbek","Xudoyorov Maqsadbek",
        "Ismatov Diyorbek","Istamqulova Sitora","Mamatkarimova Shohsanam"
    ]
}

TEACHER_DATA = {
    "electro": ["Murodaliyeva Iroda","Kuchmurodov Ibrohim"],
    "hvac": ["Usmonjonov Odilbek","Sajid Azca"]
}

# ==== Хранение пользовательских выборов ====
user_data = {}

# ==== ОБРАБОТЧИКИ ====

# /start - стартовое меню
@router.message(Command("start"))
async def start_handler(message: types.Message, state: FSMContext):
    await state.clear()
    buttons = [
        [InlineKeyboardButton(text="👨‍🎓 Я студент", callback_data="role_student")],
        [InlineKeyboardButton(text="👨‍🏫 Я преподаватель", callback_data="role_teacher")],
    ]
    kb = InlineKeyboardMarkup(inline_keyboard=buttons)
    await message.answer("Кто вы?", reply_markup=kb)
    try:
        await bot.send_message(ADMIN_ID, f"👀 @{message.from_user.username or message.from_user.id} запустил(а) бота")
    except:
        pass

# выбор роли
@router.callback_query(F.data.startswith("role_"))
async def role_handler(query: types.CallbackQuery, state: FSMContext):
    role = query.data.split("_")[1]
    user_data[query.from_user.id] = {"role": role}
    await state.update_data(role=role)
    buttons = [
        [InlineKeyboardButton(text="📊 DATA ELECTRO", callback_data="direction_electro")],
        [InlineKeyboardButton(text="❄️ DATA HVAC", callback_data="direction_hvac")],
        [InlineKeyboardButton(text="⬅️ Назад", callback_data="role_back")],
    ]
    kb = InlineKeyboardMarkup(inline_keyboard=buttons)
    await query.message.edit_text("Выберите направление:", reply_markup=kb)
    try:
        await bot.send_message(ADMIN_ID, f"👤 @{query.from_user.username or query.from_user.id} выбрал(а) роль: {role}")
    except:
        pass

# Назад к выбору роли
@router.callback_query(F.data == "role_back")
async def back_to_role(query: types.CallbackQuery):
    buttons = [
        [InlineKeyboardButton(text="👨‍🎓 Я студент", callback_data="role_student")],
        [InlineKeyboardButton(text="👨‍🏫 Я преподаватель", callback_data="role_teacher")],
    ]
    kb = InlineKeyboardMarkup(inline_keyboard=buttons)
    await query.message.edit_text("Кто вы?", reply_markup=kb)

# выбор направления
@router.callback_query(F.data.startswith("direction_"))
async def direction_handler(query: types.CallbackQuery, state: FSMContext):
    direction = query.data.split("_")[1]
    data = await state.get_data()
    role = data.get("role")
    user_data[query.from_user.id]["direction"] = direction
    
    # определение списка имен
    names = STUDENT_DATA.get(direction, []) if role == "student" else TEACHER_DATA.get(direction, [])
    if not names:
        await query.answer("❌ Нет данных", show_alert=True)
        return
    
    # формируем кнопки по именам
    buttons = [[InlineKeyboardButton(text=name, callback_data=f"name_{name}")] for name in names]
    buttons.append([InlineKeyboardButton(text="⬅️ Назад", callback_data="direction_back")])
    kb = InlineKeyboardMarkup(inline_keyboard=buttons)
    await query.message.edit_text("Выберите своё имя:", reply_markup=kb)
    try:
        await bot.send_message(ADMIN_ID, f"👤 @{query.from_user.username or query.from_user.id} выбрал(а) направление: {direction}")
    except:
        pass

# Назад к выбору направления
@router.callback_query(F.data == "direction_back")
async def back_to_direction(query: types.CallbackQuery, state: FSMContext):
    buttons = [
        [InlineKeyboardButton(text="📊 DATA ELECTRO", callback_data="direction_electro")],
        [InlineKeyboardButton(text="❄️ DATA HVAC", callback_data="direction_hvac")],
        [InlineKeyboardButton(text="⬅️ Назад", callback_data="role_back")]
    ]
    kb = InlineKeyboardMarkup(inline_keyboard=buttons)
    await query.message.edit_text("Выберите направление:", reply_markup=kb)

# Выбор имени
@router.callback_query(F.data.startswith("name_"))
async def name_handler(query: types.CallbackQuery):
    name = query.data.replace("name_", "")
    user_data[query.from_user.id]["name"] = name
    role = user_data[query.from_user.id]["role"]
    try:
        await bot.send_message(ADMIN_ID, f"👤 @{query.from_user.username or query.from_user.id} выбрал(а) имя: {name}")
    except:
        pass

    # меню для студента
    if role == "student":
        buttons = [
            [InlineKeyboardButton("Сообщить об отсутствии", callback_data="cmd_report")],
            [InlineKeyboardButton("Меню столовой", callback_data="cmd_canteen")],
            [InlineKeyboardButton("Мои дедлайны", callback_data="cmd_deadline")],
            [InlineKeyboardButton("Общежитие", callback_data="cmd_dormitory")],
            [InlineKeyboardButton("⬅️ Назад", callback_data="direction_back")],
        ]
        kb = InlineKeyboardMarkup(inline_keyboard=buttons)
        await query.message.edit_text(f"Привет, {name}! Выберите действие:", reply_markup=kb)
    # меню для преподавателя
    else:
        buttons = [
            [InlineKeyboardButton("Мои студенты", callback_data="cmd_my_students")],
            [InlineKeyboardButton("Все студенты", callback_data="cmd_all_students")],
            [InlineKeyboardButton("Общежитие", callback_data="cmd_dormitory")],
            [InlineKeyboardButton("Сообщить об отсутствии", callback_data="cmd_report")],
            [InlineKeyboardButton("⬅️ Назад", callback_data="direction_back")],
        ]
        kb = InlineKeyboardMarkup(inline_keyboard=buttons)
        await query.message.edit_text(f"Здравствуйте, {name}! Выберите действие:", reply_markup=kb)

# ==== ОБРАБОТЧИКИ ДЛЯ КОМАНД-МЕНЮ ====

# Сообщить об отсутствии
@router.callback_query(F.data == "cmd_report")
async def report_absence_start(query: types.CallbackQuery, state: FSMContext):
    await query.message.edit_text("Пожалуйста, укажите причину отсутствия (текстом):")
    await state.set_state(UserStates.waiting_for_report_absence)

@router.message(UserStates.waiting_for_report_absence)
async def report_absence_finish(message: types.Message, state: FSMContext):
    user_entry = user_data.get(message.from_user.id, {})
    name = user_entry.get("name", "Неизвестно")
    direction = user_entry.get("direction", "Неизвестно")
    role = user_entry.get("role", "Неизвестно")
    text = message.text

    try:
        await bot.send_message(ADMIN_ID, f"📝 Сообщение об отсутствии\nОт: {name}\nРоль: {role}\nГруппа: {direction}\nПричина: {text}\nОт user: @{message.from_user.username or message.from_user.id}")
    except:
        pass
    await message.answer("✅ Ваше сообщение отправлено администрации.\n\nДля возврата /start")
    await state.clear()

# Меню столовой
@router.callback_query(F.data == "cmd_canteen")
async def canteen_menu_handler(query: types.CallbackQuery):
    menu_text = (
        "🍽️ *Меню столовой на сегодня:*\n"
        "- Суп\n"
        "- Макароны с курицей\n"
        "- Чай\n"
        "- Десерт\n"
    )
    await query.message.edit_text(menu_text, parse_mode="Markdown")

# Мои дедлайны
@router.callback_query(F.data == "cmd_deadline")
async def deadline_handler(query: types.CallbackQuery):
    await query.message.edit_text("⏰ У вас нет активных дедлайнов.")

# Общежитие
@router.callback_query(F.data == "cmd_dormitory")
async def dormitory_handler(query: types.CallbackQuery):
    await query.message.edit_text("🏡 Ваша заявка на общежитие принята. Для подробностей обратитесь к администрации.")

# Мои студенты (для преподавателя)
@router.callback_query(F.data == "cmd_my_students")
async def my_students_handler(query: types.CallbackQuery):
    user_entry = user_data.get(query.from_user.id, {})
    direction = user_entry.get("direction", "electro")
    students = STUDENT_DATA.get(direction, [])
    text = "👨‍🎓 *Ваши студенты:*\n" + "\n".join([f"{i+1}. {n}" for i, n in enumerate(students)])
    await query.message.edit_text(text, parse_mode="Markdown")

# Все студенты (для преподавателя)
@router.callback_query(F.data == "cmd_all_students")
async def all_students_handler(query: types.CallbackQuery):
    text = "👨‍🎓 *Все студенты:*\n"
    for direc, students in STUDENT_DATA.items():
        text += f"\n*{direc.upper()}:*\n"
        text += "\n".join([f"{i+1}. {n}" for i, n in enumerate(students)])
        text += "\n"
    await query.message.edit_text(text, parse_mode="Markdown")

# ==== Стандартные команды ====

@router.message(Command("help"))
async def help_handler(message: types.Message):
    help_text = (
        "📋 *О боте:*\n"
        "Этот бот помогает студентам и преподавателям получать важную информацию.\n\n"
        "*Команды:*\n"
        "/start — начать работу\n"
        "/help — справка\n"
        "/cancel — отменить действие\n"
        "/contact — контакты\n"
    )
    await message.answer(help_text, parse_mode="Markdown")

@router.message(Command("contact"))
async def contact_handler(message: types.Message):
    await message.answer(f"📞 Контакт администратора: `{ADMIN_ID}`", parse_mode="Markdown")

@router.message(Command("cancel"))
async def cancel_handler(message: types.Message, state: FSMContext):
    await state.clear()
    await message.answer("✅ Операция отменена. Для начала заново — /start")

# Обработка неизвестных сообщений
@router.message()
async def unknown_handler(message: types.Message):
    await message.answer("❌ Неизвестная команда. Для начала — /start или /help.")

# ==== Главная функция ====

async def main():
    dp.include_router(router)
    print("🤖 Бот запущен и готов к работе!")
    await bot.delete_webhook(drop_pending_updates=True)
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
