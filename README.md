 Portal Technologiczny – Projekt WWW

Projekt statycznej strony internetowej utworzony w ramach laboratoriów z przedmiotu **Tworzenie stron WWW oraz systemy CMS**. Serwis wykorzystuje semantyczny kod HTML5 oraz style CSS i jest automatycznie publikowany (CI/CD) na platformach **GitHub Pages** oraz **Cloudflare Pages**.

 Uruchomienie lokalne (Docker / Podman Compose)

Aby uruchomić środowisko serwerowe lokalnie (Nginx + Caddy):
1. Skopiuj plik `.env.example` do `.env`.
2. Uruchom kontenery poleceniem: `docker compose up -d`
3. Otwórz w przeglądarce:
   - Serwer Nginx: `http://localhost:8090`
   - Serwer Caddy: `http://localhost:8000`
4. Zatrzymanie środowiska: `docker compose down`