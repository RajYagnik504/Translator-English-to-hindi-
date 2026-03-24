# Translator-English-to-hindi-
i have made an translator which can reply in hindi and as well as in English
import requests

MY_KEY = "AIzaSyBCkuXdVyGHD3Q2XYHaIjlgUrNlrEHLNJw"

def translator(text_to_translate):
  url = f"https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key={MY_KEY}"
  headers = {'Content-Type': 'application/json'}

  #Prompt Engineering
  #hum google to bata rahe hai ki usse "Translator" banana hai
  prompt = f"Translate this text into Hindi: '{text_to_translate}'"

  payload = {
      "contents": [{'parts':[{'text':prompt}]}]
  }
  response = requests.post(url,headers=headers,json=payload)

  #Agar key glagat hui hai toh
  try:
    data = response.json()
    return data['candidates'][0]['content']['parts'][0]['text']
  except:
    return "Error: Output nahi aya."



#Project Run time
english_text = "Data Science is the future of jobs"
print(f"English:{english_text}")
print("hindi:" + translator(english_text))
