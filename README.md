# -Project-AI-Chat-Bot-Terminal-Offline-Simple-AI-
🚀 Fitur Bisa jawab pertanyaan dasar Efek typing biar realistis Random respon (nggak kaku) Bisa kamu kembangkan jadi AI lebih pintar
🧠 Kode Python
import time
import random

def typing(text, delay=0.03):
    for char in text:
        print(char, end="", flush=True)
        time.sleep(delay)
    print()

responses = {
    "halo": ["Halo juga!", "Hai 👋", "Halo, ada yang bisa aku bantu?"],
    "siapa kamu": ["Aku AI sederhana 😎", "Aku chatbot buatan Python", "Teman ngobrol kamu 🤖"],
    "apa kabar": ["Aku baik!", "Lagi santai nih 😁", "Selalu siap bantu kamu!"],
    "nama": ["Namaku BotX", "Kamu bisa panggil aku AI Bot", "Aku belum punya nama tetap 😅"],
    "bye": ["Sampai jumpa!", "Bye 👋", "Jangan lupa balik lagi ya!"]
}

def get_response(user_input):
    user_input = user_input.lower()

    for key in responses:
        if key in user_input:
            return random.choice(responses[key])

    return random.choice([
        "Hmm aku belum ngerti itu 🤔",
        "Coba tanya yang lain 😅",
        "Menarik... tapi aku belum paham",
    ])

def chat():
    typing("🤖 AI Bot aktif... ketik 'bye' untuk keluar\n")

    while True:
        user = input("Kamu: ")
        if user.lower() == "bye":
            typing(random.choice(responses["bye"]))
            break

        response = get_response(user)
        typing("Bot: " + response)

if __name__ == "__main__":
    chat()
    ▶️ Cara jalanin
    python bot.py
    ⚡ Bonus Ide Project Lagi (kalau mau lanjut)
Kalau kamu mau isi repo banyak, ini ide lain:
🔐 Password Generator + Strength Checker
🎮 Game Tebak Angka dengan UI
📊 Mini Dashboard (Python + grafik)
🤖 Bot auto komen (simulasi)
🧠 Memory game (kayak tes otak)
