# Bot-
import telebot  # 🔑 المفتاح السحري من BotFather TOKEN = "8013812324:AAFH7sFmMDiBeeE0KNz6J2pLL0c6csfxFdM"  bot = telebot.TeleBot(TOKEN)  # أمر /start @bot.message_handler(commands=['start']) def start(message):     bot.reply_to(message, "👋 مرحبا! أنا صديقك البوت 🤖")  # أمر /help @bot.message_handler(commands=['help']) def
