import pygame
import math
import random

# --- AYARLAR ---
GENISLIK, YUKSEKLIK = 1200, 800
ASVALT_RENK = (15, 15, 15)  # Daha koyu cyberpunk zemin
NEON_MAVI = (0, 255, 255)
NEON_KIRMIZI = (255, 0, 100)
NEON_YESIL = (50, 255, 50)  # Hacker yeşili
TURBO_RENK = (255, 200, 0)

WIN_SCORE = 5  # Kaç araç geçince hacker modu açılsın?

# --- HACKER EFEKT SINIFI ---
class MatrixRain:
    def __init__(self):
        self.font = pygame.font.SysFont("msmincho", 20)
        self.columns =  [0] * (GENISLIK // 20)
        self.chars = "アァカサタナハマヤャラワガザダバパイィキシチニヒミリヰギジヂビピウゥクスツヌフムユュルグズブヅプエェケセテネヘメレヱゲゼデベペオォコソトノホモヨョロヲゴゾドボポヴッン01"

    def draw(self, ekran):
        for i in range(len(self.columns)):
            char = random.choice(self.chars)
            
            # Rastgele yeşil tonları
            green_val = random.randint(150, 255)
            color = (0, green_val, 0)
            
            # İlk karakter daha parlak
            if self.columns[i] == 0: color = (200, 255, 200)

            x = i * 20
            y = self.columns[i] * 20
            
            pencere = self.font.render(char, True, color)
            ekran.blit(pencere, (x, y))

            # Sütunu aşağı kaydır
            if self.columns[i] * 20 > YUKSEKLIK and random.random() > 0.975:
                self.columns[i] = 0
            else:
                self.columns[i] += 1

# --- ARABA SINIFI ---
class Araba:
    def __init__(self, x, y, renk, neon_renk, isim="Oyuncu"):
        self.x, self.y = x, y
        self.renk = renk
        self.neon_renk = neon_renk # Neon parlama rengi
        self.orijinal_renk = renk
        self.ac = 0
        self.hiz = 0
        self.max_hiz = 8
        self.ivme = 0.2
        self.surtunme = 0.05
        self.turbo_miktari = 100
        
        # Görsel Yüzey
        self.yuzey = pygame.Surface((50, 30), pygame.SRCALPHA)
        pygame.draw.rect(self.yuzey, self.renk, (0, 0, 50, 30), border_radius=8)

    def guncelle(self, tuslar, mod="normal"):
        if mod == "hacker":
            self.hiz = 0 # Hacker modunda hareket etmesin
            return

        # 1. Turbo Kontrolü
        su_anki_max = self.max_hiz
        if tuslar[pygame.K_LSHIFT] and self.turbo_miktari > 0:
            su_anki_max *= 1.8
            self.turbo_miktari -= 1.5
            self.renk = TURBO_RENK
        else:
            self.renk = self.orijinal_renk
            if self.turbo_miktari < 100: self.turbo_miktari += 0.2

        # 2. Hareket
        if tuslar[pygame.K_UP]:
            self.hiz = min(self.hiz + self.ivme, su_anki_max)
        elif tuslar[pygame.K_DOWN]:
            self.hiz = max(self.hiz - self.ivme, -3)
        else:
            if self.hiz > 0: self.hiz -= self.surtunme
            elif self.hiz < 0: self.hiz += self.surtunme

        # 3. Dönüş
        if self.hiz != 0:
            donus_yonu = 1 if self.hiz > 0 else -1
            if tuslar[pygame.K_LEFT]: self.ac += 5 * donus_yonu
            if tuslar[pygame.K_RIGHT]: self.ac -= 5 * donus_yonu

        # 4. Pozisyon
        rad = math.radians(self.ac)
        self.x += self.hiz * math.cos(rad)
        self.y -= self.hiz * math.sin(rad)
        
        # Ekran Sınırları Kontrolü
        self.x = max(25, min(GENISLIK - 25, self.x))
        self.y = max(15, min(YUKSEKLIK - 15, self.y))

    def ciz(self, ekran, parlat=False):
        # Neon Parlama Efekti (Bloom)
        if parlat:
            for size in range(50, 20, -5): # Dıştan içe katmanlar
                alpha = 100 - size * 1.5
                if alpha <= 0: alpha = 10
                glowing_surf = pygame.Surface((size*2, size*1.2), pygame.SRCALPHA)
                pygame.draw.ellipse(glowing_surf, (*self.neon_renk, alpha), (0, 0, size*2, size*1.2))
                rotated_glow = pygame.transform.rotate(glowing_surf, self.ac)
                ekran.blit(rotated_glow, rotated_glow.get_rect(center=(self.x, self.y)))

        # Arabanın Kendisi
        pygame.draw.rect(self.yuzey, self.renk, (0, 0, 50, 30), border_radius=8)
        dondurulmus = pygame.transform.rotate(self.yuzey, self.ac)
        rect = dondurulmus.get_rect(center=(self.x, self.y))
        ekran.blit(dondurulmus, rect.topleft)

# --- ANA DÖNGÜ ---
def main():
    pygame.init()
    ekran = pygame.display.set_mode((GENISLIK, YUKSEKLIK))
    pygame.display.set_caption(">> CYBER_RACER v1.0 // ACCESS_THE_SYSTEM")
    saat = pygame.time.Clock()
    
    # Fontlar
    hud_font = pygame.font.SysFont("Courier New", 20, bold=True)
    hacker_font = pygame.font.SysFont("Courier New", 40, bold=True)

    oyuncu = Araba(100, 400, (30, 144, 255), NEON_MAVI)
    rakip = Araba(800, 400, (220, 20, 60), NEON_KIRMIZI)
    rakip.hiz = 4
    
    matrix_rain = MatrixRain()
    
    skor = 0
    oyun_modu = "normal" # "normal" veya "hacker"
    
    calisiyor = True
    while calisiyor:
        
        # Temizleme
        if oyun_modu == "normal":
            ekran.fill(ASVALT_RENK)
        else:
            # Hacker modunda ekran tam siyah olmalı
            ekran.fill((0, 0, 0))

        # Olaylar
        for olay in pygame.event.get():
            if olay.type == pygame.QUIT: calisiyor = False
            # Hacker modundan çıkmak için ENTER
            if oyun_modu == "hacker" and olay.type == pygame.KEYDOWN:
                if olay.key == pygame.K_RETURN:
                    oyun_modu = "normal"
                    skor = 0
                    oyuncu.x, oyuncu.y = 100, 400
                    rakip.x, rakip.y = 800, 400

        tuslar = pygame.key.get_pressed()
        
        # --- MANTIK DÖNGÜSÜ ---
        if oyun_modu == "normal":
            oyuncu.guncelle(tuslar)
            
            # Rakip Bot Mantığı
            rakip.x += rakip.hiz
            rakip.y += math.sin(pygame.time.get_ticks() * 0.005) * 2
            
            # Skor ve Geçme Kontrolü
            if oyuncu.x > rakip.x + 80:
                skor += 1
                rakip.x += 1200 # Tekrar öne at
                rakip.hiz += 0.4
                
                # Hacker Modu Tetikleme
                if skor >= WIN_SCORE:
                    oyun_modu = "hacker"
                    
        elif oyun_modu == "hacker":
            # Arabalar durur, matrix yağmuru başlar
            matrix_rain.draw(ekran)

        # --- ÇİZİM DÖNGÜSÜ ---
        # Arabaları çiz (Hacker modunda neon ışıkları parlasın)
        is_parlak = (oyun_modu == "hacker")
        oyuncu.ciz(ekran, parlat=is_parlak)
        rakip.ciz(ekran, parlat=is_parlak)

        # ARAYÜZ (HUD)
        if oyun_modu == "normal":
            # Turbo Bar
            pygame.draw.rect(ekran, (50, 50, 50), (20, 20, 200, 20))
            pygame.draw.rect(ekran, NEON_MAVI, (20, 20, oyuncu.turbo_miktari * 2, 20))
            
            puan_txt = hud_font.render(f"ACCESS: {skor}/{WIN_SCORE}", True, NEON_YESIL)
            ekran.blit(puan_txt, (20, 50))
        
        elif oyun_modu == "hacker":
            # Hacker Animasyonu Metinleri
            blink = (pygame.time.get_ticks() // 400) % 2 == 0
            
            txt1 = hacker_font.render("> SYSTEM_HACKED_SUCCESSFULLY", True, NEON_YESIL)
            txt2 = hacker_font.render("> ACCESS_GRANTED // NEON_PROTOCOL", True, NEON_YESIL)
            
            if blink:
                txt3 = hud_font.render("[PRESS ENTER TO RESTART]", True, (200, 200, 200))
                ekran.blit(txt3, (GENISLIK//2 - 100, 700))
                
            ekran.blit(txt1, (GENISLIK//2 - 300, 300))
            ekran.blit(txt2, (GENISLIK//2 - 300, 360))

        pygame.display.flip()
        saat.tick(60)

    pygame.quit()

if __name__ == "__main__":
    main()
