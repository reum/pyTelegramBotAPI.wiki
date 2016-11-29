(우리가 사용하는 API들을 여기에 정리하고, 그에 대한 설명을 적어주세요)

bot.send_photo(message.chat.id, photo)

bot.polling(none_stop=False, interval=1)

bot.reply_to(message, result)

bot.send_message(chat_id, "Choose volunteer:", reply_markup=markup)

@bot.message_handler(commands=['cve'])

@bot.message_handler(func=lambda message: message.text == u'/인기기사' and message.content_type == 'text')

telebot.TeleBot(API_TOKEN)

types.KeyboardButton(u'/이슈기사')

types.ReplyKeyboardMarkup()

