# 🚀 RobloxGUIHelp & HelpStudio & BestUI+

Un toolkit avanzato per sviluppatori e scripter di Roblox, progettato per generare GUI di grande impatto visivo, animazioni fluide ed effetti particellari avanzati sia tramite **Plugin per Roblox Studio** sia tramite **Script per Executor**.

---

## 📥 Download dei Plugin per Roblox Studio

Puoi scaricare le ultime versioni dei plugin ufficiali direttamente dai link sottostanti:

1. 👉 **[Scarica RobloxGUIHelp Plugin da MEGA](https://mega.nz/file/xf4RzC5C#FH886XQvMw2LGmuFme-EEjFRn0KJ91nbPf6fX2Ozl14)** *(Generatore di GUI ed Effetti)*
2. 👉 **[Scarica BestUI+ Plugin da MEGA](https://mega.nz/file/UShz1YzY#X6m4CdyJHb138355pYhJiOgBoU_nCrjhOgkNxBy7W9g)** *(Libreria Icone, Texture, Animazioni Testo & Setup Cmdr)*

---

## 📂 Contenuto del Repository & Suite

Questo progetto include tre strumenti principali per potenziare il tuo workflow su Roblox:

1. **`HelpStudio.lua`** (Modulo per Executor / Scripting)
   - Un modulo completo e leggero che gestisce una vasta gamma di effetti visivi, oscillazioni, particelle a scoppio, comete cadenti e animazioni di testo dinamiche.
   - Progettato per essere eseguito tramite executor o caricato dinamicamente via `loadstring`.
2. **Plugin RobloxGUIHelp** (Scaricabile dal primo link MEGA)
   - Un plugin integrato per Roblox Studio dotato di interfaccia grafica split-screen.
   - Include un **Code Viewer live a righe multiple** (senza limiti di altezza) che scarica e sincronizza automaticamente gli aggiornamenti del modulo direttamente da GitHub.
   - Permette di selezionare qualsiasi `ScreenGui` o `Frame` e generare istantaneamente i bottoni personalizzati con un solo click.
3. **Plugin BestUI+** (Scaricabile dal secondo link MEGA)
   - Un hub completo ricco di **icone gratuite pronte all'uso** da inserire subito nelle tue interfacce senza perdere tempo a cercare ID.
   - Include una collezione di **Texture di alta qualità per UI** per dare profondità e stile professionale a frame e pulsanti.
   - Offre **animazioni preimpostate per i testi** facilmente applicabili ai tuoi elementi `TextLabel` e `TextButton`.
   - Integra uno strumento extra per **installare e configurare Cmdr** (la console di comandi admin per sviluppatori) nei tuoi giochi con estrema facilità.

---

## ✨ Effetti e Funzioni Disponibili (`HelpStudio`)

Il modulo mette a disposizione una serie di funzioni pronte all'uso:

* **`CreateShake`**: Effetto di oscillazione dinamica del bottone basato sulla vicinanza del mouse.
* **`CreateClickEffect`**: Genera un'esplosione di icone particellari personalizzabili intorno al cursore/pulsante al click.
* **`CreateBurst`**: Sfondo rotante continuo con effetto visivo dinamico.
* **`CreateImageFall`**: Pioggia/caduta fluida di comete o icone dall'alto dello schermo.
* **`CreateTextSmooth`**: Effetto onda luminosa scorrevole e gradiente sui testi (`RichText`).
* **`CreateBigEffect` / `CreateUpEffect`**: Animazioni di ingrandimento e sollevamento al passaggio del mouse (`MouseEnter` / `MouseLeave`).
* **`CreateShakeLoop`**: Oscillazione continua automatica in loop.
* **`CreateClickMini`**: Effetto "squish" (rimpicciolimento rapido e ritorno alla dimensione originale) al click.
* **`CoolImgBtn` / `CoolFrameImgBtn` / `CoolImgBtnWithImg`**: Template completi di pulsanti stilosi dotati di bordi, gradienti, font retro personalizzati e pacchetti di effetti pre-configurati.

---

## 💻 Esempi di Codice Lua (`HelpStudio.lua`)

> **Nota:** Sostituisci l'URL raw di GitHub e gli ID delle immagini (`rbxassetid://...`) con i tuoi valori reali; se nel tuo `HelpStudio.lua` alcune funzioni accettano parametri aggiuntivi o in ordine diverso, adattali alla firma definita nel modulo.

### 1. Caricare il modulo via `loadstring` (Executor) o `require` (Studio)

```lua
-- Via Executor (sostituisci con il link raw di HelpStudio.lua su GitHub)
local HelpStudio = loadstring(game:HttpGet("https://githubusercontent.com"))()

-- Oppure in Roblox Studio, se il modulo è in ReplicatedStorage:
-- local HelpStudio = require(game:GetService("ReplicatedStorage"):WaitForChild("HelpStudio"))
```

### 2. Creare un pulsante completo con template (`CoolImgBtn`)

```lua
local Players = game:GetService("Players")
local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "HelpStudioDemo"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

local imgId = "rbxassetid://000000000"  -- Immagine principale del bottone
local iconId = "rbxassetid://000000000" -- Icona usata per le particelle
local nicon = 8                         -- Numero di particelle al click
local txt = "GIOCA"                     -- Testo del pulsante

local btn = HelpStudio.CoolImgBtn(screenGui, imgId, iconId, nicon, txt)
```

### 3. Applicare effetti singoli a bottoni, testi e schermata

```lua
-- Interazioni al passaggio del mouse e al click su un GuiButton esistente
HelpStudio.CreateBigEffect(btn)
HelpStudio.CreateUpEffect(btn)
HelpStudio.CreateShake(btn)
HelpStudio.CreateClickMini(btn)
HelpStudio.CreateClickEffect(btn, iconId, nicon)

-- Animazioni continue (sfondo rotante e oscillazione in loop)
HelpStudio.CreateBurst(btn, imgId)
HelpStudio.CreateShakeLoop(btn)

-- Testo con effetto onda luminosa e gradiente (richiede RichText attivo)
local label = btn:FindFirstChildWhichIsA("TextLabel")
if label then
    label.RichText = true
    HelpStudio.CreateTextSmooth(label)
end

-- Pioggia di comete o icone dall'alto dello schermo
HelpStudio.CreateImageFall(screenGui, iconId)
```

---

## 🛠️ Tutorial: Come Installare e Usare i Plugin in Roblox Studio

### 📍 Dove si devono mettere i plugin?

I file dei plugin in Roblox Studio (`.rbxmx` o `.lua`) devono essere inseriti nella cartella locale dei plugin di Roblox sul tuo computer.

**Metodo Consigliato (Cartella Plugins Locale):**

1. Scarica i file dei plugin dai link MEGA sopra indicati.
2. Apri Roblox Studio.
3. Vai nella scheda **Plugins** in alto e clicca su **Plugins Folder** (Cartella dei Plugin). Questo aprirà la cartella ufficiale sul tuo PC (solitamente situata in `AppData\Local\Roblox\Plugins`).
4. Sposta o incolla entrambi i file dei plugin scaricati all'interno di quella cartella.
5. Riavvia Roblox Studio: i plugin compariranno automaticamente nella barra degli strumenti.

### 🎮 Come si usano:

* **Per RobloxGUIHelp:** Clicca su **"HelpStudio"** nella barra degli strumenti, seleziona una `ScreenGui` o un `Frame` nell'`Explorer`, inserisci gli ID desiderati (`imgId`, `iconId`, `nicon`, `txt`) e clicca su un pulsante di generazione (es. *Crea CoolImgBtn*).
* **Per BestUI+:** Apri **BestUI+** dalla barra degli strumenti per sfogliare e applicare con un click icone gratuite, texture UI e animazioni di testo sugli elementi selezionati, oppure usa l'opzione dedicata per generare istantaneamente la struttura di **Cmdr** nel tuo progetto.
