<p align="left">
  <a href="https://youtu.be/iiCTDuBnHTM">
    <img src="https://ytcards.demolab.com/?id=iiCTDuBnHTM&title=Membangun+Jaringan+Sederhana+Dengan+DHCP+DNS+Web+Server&lang=en&background_color=%230d1117&title_color=%23ffffff&stats_color=%23dedede&max_title_lines=1&width=350&border_radius=8" alt="Membangun Jaringan Sederhana dengan DHCP DNS Web Server" />
  </a>
</p>

Di video kali ini kita akan belajar cara **membangun jaringan lokal sederhana** menggunakan satu mesin Linux sebagai DHCP, DNS, dan Web Server (lengkap dengan konfigurasi ISC DHCP / BIND9 / Nginx pada Debian), serta dua mesin client yang terhubung melalui switch. Tutorial menuntun langkah demi langkah sehingga client dapat otomatis mendapat IP, melakukan name resolution, dan mengakses halaman web yang dihosting di server. :contentReference[oaicite:0]{index=0}

⚡ Langkah - langkah (ringkasan):

  • Menyiapkan topologi: 1 server (DHCP/DNS/Web) + 2 client + 1 switch.  
  • Konfigurasi IP statis pada server dan pengaturan interface di Debian.  
  • Instalasi & konfigurasi DHCP (`isc-dhcp-server`) — membuat subnet, rentang IP (range), option routers & DNS.  
  • Instalasi & konfigurasi BIND9 untuk DNS lokal (zone, A record untuk domain internal).  
  • Instalasi & konfigurasi Nginx (HTTP server) untuk men-deploy halaman web sederhana.  
  • Testing: verifikasi lease DHCP pada client, pengecekan resolusi nama (`nslookup`/`dig`), akses website via domain dari browser client.  
  • Troubleshooting & verifikasi akhir (cek service status, log, dan konektivitas).

🔗 Sumber & referensi:

  • YouTube — *Membangun Jaringan Sederhana dengan DHCP DNS Web Server*. :contentReference[oaicite:1]{index=1}  
  • Dokumentasi Debian / Nginx / BIND9 (direferensikan dalam video). :contentReference[oaicite:2]{index=2}

📱 Social Media:

  Instagram: @rkyla_m  
  LinkedIn: https://www.linkedin.com/in/rakakaylam/

💝 Support Channel:

  Donasi: https://saweria.co/rakaky

🏷️ Tags: #Debian #DHCPServer #BIND9 #DNS #Nginx #WebServer #CiscoPacketTracer #NetworkingBasics #ServerConfiguration #NetworkSimulation #LinuxServer #belajarciscodasar

Sekian dan terima kasih!

Jangan lupa like, comment and subscribe untuk konten Linux & networking lainnya! 🚀
