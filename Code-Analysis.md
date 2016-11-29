# pyTelegramBotAPI
 - 이 프로젝트(eternnoir/pyTelegramBotAPI
)는 Telegram 메신저가 공식적으로 제공하는 Bot API를 Python에서 사용이 가능하도록 거의 모든 기능을 Wrapping 해둔 프로젝트입니다.
 - Telegram이 제공하는 기능이 매우 많아서 이 문서에는 pyTelegramBotAPI for sejong 에서 실질적으로 사용하는 일부 기능만 정리했습니다.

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

