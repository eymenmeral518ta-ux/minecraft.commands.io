# === MONEY SYSTEM (MCPE / Bedrock) ===
# === PARA SİSTEMİ (MCPE / Bedrock) ===

## Description / Açıklama
# Players earn money based on the number of gold ingots in their inventory.
# Her oyuncu envanterindeki altın külçelerine göre para kazanır.
# Each gold ingot equals 100 TL.
# Her altın külçesi 100 TL değerindedir.

## Features / Özellikler
# 1️⃣ Inventory check / Envanter kontrolü
# 2️⃣ Money calculation (1 gold = 100 TL) / Para hesaplama (1 altın = 100 TL)
# 3️⃣ Display with scoreboard / Skor tahtasında gösterim

## Setup Steps / Kurulum Adımları

#### 1️⃣ Create Scoreboard / Skor tahtası oluştur
/scoreboard objectives add Money dummy "Money"
/scoreboard objectives add Money dummy "Para"

#### 2️⃣ Count Gold Ingots / Altın külçelerini say
/scoreboard objectives add GoldCount dummy "Gold Count"
/scoreboard objectives add GoldCount dummy "Altın Sayısı"
/execute as @a run scoreboard players set @s GoldCount 0
/execute as @a[hasitem={item=gold_ingot}] run scoreboard players add @s GoldCount 1

#### 3️⃣ Calculate Money / Parayı hesapla (1 gold = 100 TL)
/scoreboard players operation @a Money = @a GoldCount
/scoreboard players operation @a Money *= 100

#### 4️⃣ Display Money on Sidebar / Parayı sidebar’da göster
/scoreboard objectives setdisplay sidebar Money

## Notes / Notlar
# - The hasitem command may behave differently depending on the MCPE version.
#   hasitem komutu, MCPE sürümüne bağlı olarak farklı çalışabilir.
# - Scoreboard values are calculated per player.
#   Skor tahtası değerleri her oyuncu için ayrı hesaplanır.
# - Copy and paste this block as a single code block.
#   Bu bloğu tek bir komut bloğu olarak kopyalayıp yapıştırabilirsiniz.
