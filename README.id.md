<p align="center">
  <img src="docs/images/tap-icon.png" alt="Ranarth GUI logo" width="180">
</p>

# Ranarth GUI Library

Ranarth GUI adalah Custom UI Library untuk Roblox yang bersih, modern, dan sangat fleksibel. Cocok untuk membuat plugin game atau menjalankan script, dilengkapi sistem Config otomatis, Visual Effect Engine 10 tema secara live, Layouting dinamis (Group & HStack), Image Panel untuk preview, Smart Anti-Spam Notifications, Interactive Color Buttons, Log Terminal bawaan, dan animasi yang sangat teroptimasi serta bebas memory leak.

[English](README.md) · **Bahasa Indonesia**

## Tema

Kesepuluh tema bawaan dilengkapi efek background animasi secara live. Preview di bawah ini dirender dari definisi tema di `main.lua`; di dalam game, efeknya beranimasi secara real time.

<table>
  <tr>
    <td align="center" width="50%"><img src="docs/images/themes/01-space.jpg" alt="Space theme"><br><b>Space</b></td>
    <td align="center" width="50%"><img src="docs/images/themes/02-sakura.jpg" alt="Sakura theme"><br><b>Sakura</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/themes/03-cake.jpg" alt="Cake theme"><br><b>Cake</b></td>
    <td align="center" width="50%"><img src="docs/images/themes/04-retro-y2k.jpg" alt="Retro Y2K theme"><br><b>Retro Y2K</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/themes/05-mystic-grimoire.jpg" alt="Mystic Grimoire theme"><br><b>Mystic Grimoire</b></td>
    <td align="center" width="50%"><img src="docs/images/themes/06-aurora-dreams.jpg" alt="Aurora Dreams theme"><br><b>Aurora Dreams</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/themes/07-matrix-code.jpg" alt="Matrix Code theme"><br><b>Matrix Code</b></td>
    <td align="center" width="50%"><img src="docs/images/themes/08-ocean-breeze.jpg" alt="Ocean Breeze theme"><br><b>Ocean Breeze</b></td>
  </tr>
  <tr>
    <td align="center" width="50%"><img src="docs/images/themes/09-sunset-horizon.jpg" alt="Sunset Horizon theme"><br><b>Sunset Horizon</b></td>
    <td align="center" width="50%"><img src="docs/images/themes/10-midnight-purple.jpg" alt="Midnight Purple theme"><br><b>Midnight Purple</b></td>
  </tr>
</table>

---

## Instalasi & Memuat Library

Muat library-nya langsung menggunakan `loadstring`.

```lua
local RanarthLib = loadstring(game:HttpGet("https://github.com/ranarth/Ranarth-GUI/releases/latest/download/main.lua"))()
```

---

## 1. Membuat Window Utama

Inisialisasi tampilan window utama. Kamu bisa mengatur tema awal, ukuran, posisi tab, keybind toggle, sistem penyimpanan config, dan proteksi anti-spam.

```lua
local Window = RanarthLib:CreateWindow({
    Title = "Ranarth GUI | Developer Build",
    Theme = "Space", -- Tema awal saat dimuat
    DefaultWidth = 580,
    DefaultHeight = 380,
    MinWidth = 450,
    MinHeight = 300,
    TabPosition = "Left", -- Pilihan: "Left" atau "Top"
    ToggleKey = Enum.KeyCode.RightControl, -- Tombol untuk menyembunyikan/menampilkan GUI
    AntiSpam = true, -- Aktif/nonaktif proteksi Anti-Spam Notification
    MinimizeIcon = nil, -- Ikon tombol minimize melayang: nil = logo Ranarth GUI bawaan, "rbxassetid://123", URL PNG, atau false untuk teks "TAP" biasa
    ConfigurationSaving = {
        Enabled = true,
        FolderName = "Ranarth_Plugin_Data",
        FileName = "DefaultConfig"
    }
})
```
***Catatan:** Klik tombol `-` di kanan atas header untuk meminimalkan panel utama menjadi tombol logo melayang yang bisa digeser bebas. Isi `MinimizeIcon` dengan asset id Roblox atau URL PNG untuk memakai gambar sendiri, atau `false` untuk tombol teks "TAP" biasa.*

---

## 2. Sistem Tema Live & Visual Effects Engine

Ranarth GUI dilengkapi **10 tema bawaan** dan Theme Visual Effects Engine live yang merender background animasi real time dan glowing stroke menggunakan `RunService.RenderStepped`.

### Tema Bawaan yang Tersedia:
1. `"Space"` (Tema luar angkasa biru neon gelap dengan starfield berkelip, nebula berdenyut, dan bintang jatuh)
2. `"Sakura"` (Palet pink lembut bunga sakura dengan kelopak jatuh)
3. `"Cake"` (Tema dessert cokelat pastel hangat dengan lelehan putih krem dan sprinkles pastel jarang di latar putih krem)
4. `"Retro Y2K"` (Estetika Y2K biru-putih lembut dengan garis grid dan sparkle)
5. `"Mystic Grimoire"` (Lingkaran sihir kuno dengan ring mantra berputar, rune Yunani, dan sparkle melayang)
6. `"Aurora Dreams"` (Gradient ambient lembut dengan partikel orb bercahaya yang naik)
7. `"Matrix Code"` (Hujan matrix vertikal berisi token kode Lua)
8. `"Ocean Breeze"` (Palet biru laut dalam dengan efek lapisan gelombang berputar)
9. `"Sunset Horizon"` (Efek cahaya gradient ambient sunset yang berdenyut)
10. `"Midnight Purple"` (Ungu tengah malam pekat dengan lapisan bayangan yang bergeser)

### API Kontrol Tema & Efek:
```lua
-- Ganti tema secara dinamis
RanarthLib:SetTheme("Matrix Code")

-- Aktif/nonaktif efek background animasi (true / false)
RanarthLib:SetEffectEnabled(true)

-- Atur intensitas efek (nilai antara 0.0 dan 1.0)
RanarthLib:SetEffectIntensity(0.75)
```

### Contoh: Membuat Tab Tema & Pengaturan UI
```lua
local MiscTab = Window:CreateTab({ Name = "MISCELLANEOUS", Icon = "settings" })

MiscTab:CreateSection("UI Settings")
MiscTab:CreateDivider()

-- Dropdown Pemilih Tema
MiscTab:CreateDropdown({
    Name = "UI Theme",
    Options = {
        "Space", "Sakura", "Cake", "Retro Y2K", "Mystic Grimoire",
        "Aurora Dreams", "Matrix Code", "Ocean Breeze", "Sunset Horizon", "Midnight Purple"
    },
    CurrentValue = "Mystic Grimoire",
    Flag = "d_theme",
    Callback = function(Value)
        RanarthLib:SetTheme(Value)
    end
})

-- Aktif/Nonaktif Efek Background Animasi
MiscTab:CreateToggle({
    Name = "Enable Theme Effect",
    Desc = "Turn on/off real-time animated theme background effects",
    Default = true,
    Flag = "t_effect_enabled",
    Callback = function(state)
        RanarthLib:SetEffectEnabled(state)
    end
})

-- Slider Intensitas Efek
MiscTab:CreateSlider({
    Name = "Effect Intensity",
    Min = 0,
    Max = 100,
    Increment = 5,
    CurrentValue = 75,
    Flag = "s_effect_intensity",
    Callback = function(Value)
        RanarthLib:SetEffectIntensity(Value / 100)
    end
})
```

---

## 3. Tab, Namespace & Hybrid Icon System

Tab mengorganisasi fitur-fiturmu. **Tab Namespace System** yang unik memastikan nama `Flag` tidak akan bentrok meskipun kamu memakai nama yang sama di tab berbeda.

Ranarth GUI dilengkapi **Hybrid Icon System**: 150+ ikon Lucide bawaan untuk loading instan, sekaligus bisa mengambil ekstensi berikutnya langsung dari repository GitHub eksternalmu.

**Cara Menggunakan Ikon (Mendukung semua elemen dengan properti `Icon` atau `Image`):**
1. **Nama Ikon Bawaan:** Ketik nama seperti `"home"`, `"settings"`, `"scan-face"`, `"gamepad"`, `"sword"`, `"sparkles"`, `"zap"`, dll.
2. **Roblox Asset ID & Thumbnail:** Tempel ID gambar Roblox langsung (mis. `"rbxassetid://123456789"`). GUI mendukung penuh API thumbnail yang case-sensitive seperti `"rbxthumb://type=Asset&id=12345678&w=150&h=150"` dan URL web eksternal.

```lua
local MainTab = Window:CreateTab({
    Name = "Dashboard",
    Icon = "home"
})
```

---

## 4. Elemen Standar

Bangun UI-mu menggunakan variabel Tab apa pun (mis. `MainTab`).

### Section & Divider
```lua
MainTab:CreateSection("Main Category")
MainTab:CreateDivider()
```

### Label & Tooltip
```lua
local InfoLabel = MainTab:CreateLabel({
    Name = "Environment Status",
    Desc = "All modules are running normally",
    Icon = "check"
})

-- Menempelkan Tooltip ke label
RanarthLib:CreateTooltip(InfoLabel.Frame, "Connected to the server with low latency.")

-- Update label secara dinamis:
-- InfoLabel:Set("New Status Here")
```

### Button (Dengan Fitur Lock & Dynamic Color)
Buat tombol standar, kunci jika perlu, atau ubah warna background-nya secara dinamis untuk mode yang bisa di-toggle (seperti Builder Mode) tanpa menjadikannya UI Toggle switch standar. Mendukung `Color3.fromRGB` dan `Color3.fromHex`.

```lua
local btn = MainTab:CreateButton({
    Name = "Execute Script",
    Icon = "rocket",
    Callback = function()
        print("Clicked!")
    end
})

-- Kunci tombol (opsional)
btn:Lock("Requires admin access")
-- btn:Unlock()

-- Ubah Warna Secara Dinamis (arg 1: Warna Idle, arg 2: Warna Hover)
btn:SetColor(Color3.fromRGB(40, 200, 40), Color3.fromRGB(60, 220, 60))

-- Kembalikan ke warna tema default
-- btn:ResetColor()
```

### Toggle (Switch)
```lua
MainTab:CreateToggle({
    Name = "Performance Mode",
    Desc = "Disables heavy background animations",
    Default = false,
    Flag = "t_perf_mode",
    Callback = function(state) end
})
```

### Slider (Mendukung Desimal & Increment)
```lua
MainTab:CreateSlider({
    Name = "UI Render Scale",
    Min = 0.5,
    Max = 2.0,
    Increment = 0.1,
    CurrentValue = 1.0,
    Flag = "s_ui_scale",
    Callback = function(Value) end
})
```

### Dropdown & Multi-Dropdown
```lua
MainTab:CreateDropdown({
    Name = "Select Game",
    Options = {"Arknights: Endfield", "Ananta", "Toram", "Tower of Fantasy"},
    CurrentValue = "Toram",
    Flag = "d_game",
    Callback = function(Value) end
})
```

### Input (TextBox) & Keybind
```lua
MainTab:CreateInput({
    Name = "Item ID",
    Placeholder = "Type here...",
    Callback = function(Text, EnterPressed) end
})

MainTab:CreateKeybind({
    Name = "Dash Forward",
    CurrentKey = Enum.KeyCode.F,
    Callback = function(Key) end
})
```

### Color Picker
```lua
MainTab:CreateColorPicker({
    Name = "Dominant Accent Color",
    Default = Color3.fromRGB(100, 150, 255),
    Flag = "c_accent",
    Callback = function(Color) end
})
```

---

## 5. Widget Visual & Interaktif

### Log Terminal (Console)
Terminal yang bisa di-scroll langsung di dalam UI untuk menampilkan log script, info debugging, atau feedback visual. Mendukung auto-scroll, timestamp, dan proteksi memory leak lewat pembatasan baris.

```lua
local Terminal = MainTab:CreateConsole({
    Name = "SYSTEM LOGS",
    Height = 200,
    ShowTimestamp = true, -- Otomatis memberi prefix log [HH:MM:SS]
    MaxLines = 200        -- Membatasi jumlah entri log maksimum untuk mencegah memory leak
})

Terminal:Print("Initializing system...")
Terminal:Print("Connected to server.", Color3.fromRGB(150, 150, 255)) -- Warna Kustom
Terminal:Warn("High latency detected.")
Terminal:Error("Failed to fetch asset ID: 12345678")
Terminal:Success("Payload injected successfully!")

-- Terminal:Clear() -- Membersihkan riwayat console
```

### Image Panel (Preview Item)
Panel khusus untuk menampilkan gambar thumbnail di samping judul dan deskripsi. Jika tidak ada gambar, kotak gambarnya hilang dan teksnya melebar otomatis!

```lua
local PreviewPanel = MainTab:CreateImagePanel({
    Title = "Item Preview",
    Desc = "Enter an item ID below to view details.",
    Image = "search"
})

-- Update secara dinamis:
-- PreviewPanel:SetTitle("Dominus")
-- PreviewPanel:SetDesc("Price: 10,000 Robux")
-- PreviewPanel:SetImage("rbxthumb://type=Asset&id=12345678&w=150&h=150")
-- PreviewPanel:SetImage("") -- Otomatis menyembunyikan kotak gambar!
```

### Progress Bar & Paragraph
```lua
local progress = MainTab:CreateProgressBar({
    Name = "Processing",
    Max = 100,
    CurrentValue = 45
})
-- progress:SetValue(80)

MainTab:CreateParagraph({
    Title = "Important Notes",
    Content = "Ensure all assets are loaded properly before running."
})
```

### Search Bar Bawaan
Langsung menambahkan search bar fungsional untuk mencari elemen di dalam tab saat ini.
```lua
MainTab:CreateSearchBar({Placeholder = "Search features..."})
```

---

## 6. Layouting (HStack & Group)

Kelompokkan elemenmu dengan rapi atau sejajarkan secara horizontal.

```lua
local MainGroup = MainTab:CreateGroup("Project Control")
local ButtonRow = MainGroup:CreateHStack()

ButtonRow:CreateButton({Name = "Button 1", Callback = function() end})
ButtonRow:CreateButton({Name = "Button 2", Callback = function() end})
```

---

## 7. Utilitas Global

### Smart Notification (Dengan Anti-Spam & Dukungan Gambar)
Munculkan notifikasi. Dilindungi sistem Anti-Spam Ranarth (maks 5 di layar, cooldown 0.15 detik).

```lua
-- Notifikasi Teks Standar
RanarthLib:CreateNotification("Warning", "Data synchronization complete.", 4)

-- Notifikasi dengan Ikon atau Gambar!
RanarthLib:CreateNotification("Purchase Successful", "Dominus Acquired", 4, "rbxthumb://type=Asset&id=12345678&w=150&h=150")
```

### Dialog Box (Modal)
Membekukan UI background dan meminta konfirmasi pengguna.
```lua
Window:CreateDialog("Confirmation", "Are you sure you want to run this?", {
    { Title = "Yes", Callback = function() end },
    { Title = "No", Callback = function() end }
})
```

### SubPanel
Membuka window melayang kecil yang menempel di samping GUI utama.
```lua
local sub = Window:CreateSubPanel("Additional Notes", 240, 200)
```

### Custom Floating Button
Buat tombol melayang independen yang bisa digeser bebas dengan logika dragging yang aman dari memory leak.
```lua
local myFloat = Window:CreateFloatingButton({
    Name = "Refresh: 0",
    Icon = "refresh-cw",
    Callback = function() end
})
-- myFloat:Set("Refresh: 5")
```

---

## 8. Sistem Konfigurasi & Unload

Otomatis membuat section UI untuk menyimpan dan memuat pengaturan `Flag`.
```lua
MiscTab:CreateConfigSystem()
```

Hapus UI sepenuhnya dan bersihkan semua koneksi dengan aman.
```lua
RanarthLib:Unload()
```

---

## Lisensi

Ranarth GUI adalah perangkat lunak bebas yang dilisensikan di bawah [GNU General Public License v3.0](LICENSE).
