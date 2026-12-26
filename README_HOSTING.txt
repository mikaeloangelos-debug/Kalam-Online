KALAM 5.9.44 — Paczka Live PvP (Cloudflare Pages / GitHub Pages + Supabase Realtime)
======================================================================================

1. Wrzuć `index.html` oraz swój folder `assets/` (units/, props/, tiles/, items/, voices/, music/)
   na darmowy hosting statyczny:
   - Cloudflare Pages (nielimitowane żądania statyczne na darmowym planie) lub
   - GitHub Pages.
2. Załóż darmowy projekt w Supabase (Realtime Broadcast — bez stawiania własnego serwera).
3. W grze kliknij `🌐 Online`, wpisz:
   - Supabase URL (`https://xxxx.supabase.co`)
   - Supabase Anon Key
   - tę samą nazwę pokoju (np. `kalam-1`)
   - Gracz 1 wybiera `Niebiescy`, Gracz 2 wybiera `Czerwoni`
   - kliknij `⚡ Połącz Live`.
4. Po kliknięciu `Koniec Tury` stan planszy leci na żywo do drugiego gracza.
   Jeśli brak połączenia, nadal działa fallback eksport/import pakietu tury.
