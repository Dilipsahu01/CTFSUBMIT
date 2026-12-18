# Shaastra CTF — Concise Submission Writeups

**Team Name:** SOLO  
**Lead:** Dilip Sahu  
**Email:** DILIPSAHUOP@gmail.com  

---

## 1. `osint/Git World` (20 pts)
- **Hint & Why:** A git repository (`gitquestion`) split the flag across commits and branches rather than keeping it in `HEAD`.
- **Script & Method:** A Python script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/osint/git_world/solve.py)) invoked `git -C` via `subprocess` to extract part 1 from `9033644:msg.txt`, part 2 from the `%an` author field of commit `5f1fc36`, and part 3 from `side:flag.txt`, then concatenated them.
- **Flag:** `Shaastra{m@ster_!n_g1t_commit}`

## 2. `crypto/Time Capsule` (22 pts)
- **Hint & Why:** `note.txt` leaked the sealing time (`28 Nov 2026, 11:47 PM` IST, Chennai), while [capsule.py](file:///home/dilip_sahu/shaastra_ctf/crypto/time_capsule/capsule.py) derived the AES-128-CBC key from the millisecond Unix timestamp (`SHA256(str(moment))[:16]`). A 1-minute window has only 60,000 milliseconds.
- **Script & Method:** A Python brute-force script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/crypto/time_capsule/solve.py)) iterated all 60,000 ms offsets in `23:47 IST`, decrypted `capsule.bin`, checked PKCS#7 padding, and matched `Shaastra{` at `moment=1795889870721`.
- **Flag:** `Shaastra{time.is.not.a.secret.key.2b9f}`

## 3. `misc/Labyrinth`
- **Hint & Why:** The TCP maze (`34.14.161.157:5002`) accepted `w/s/a/d` moves and placed deterministic trap cells that ended the connection on entry.
- **Script & Method:** A Python socket DFS script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/misc/labyrinth/solve.py)) tracked `(x, y)` coordinates, backtracked from dead ends, recorded trap coordinates across reconnects, and reached the exit along `ddssssddddddssddddssssss` at `(12, 12)`.
- **Flag:** `Shaastra{y0u_3sc4p3d_th3_gl4d3_n0w_run_m4z3_runn3r}`

## 4. `crypto/Constant Time` (151 pts)
- **Hint & Why:** [ctaes.py](file:///home/dilip_sahu/shaastra_ctf/crypto/constant_time/ctaes.py) dropped $GF(2^8)$ inversion from `sbox(x)`, leaving only the affine transform. Without nonlinearity, ECB encryption becomes $E_K(P) = A \cdot P \oplus \Delta_K$, where $\Delta_K$ is constant for a fixed key.
- **Script & Method:** A Python algebraic script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/crypto/constant_time/solve.py)) computed $\Delta_K = E_K(P_0) \oplus E_0(P_0)$ from known plaintext `memo.txt` and `memo.txt.enc`, verified it across all memo blocks, and decrypted `vault.txt.enc` using `decrypt_block(C ^ delta, rk0)`.
- **Flag:** `Shaastra{no.inverse.no.nonlinearity.no.secret.a6d3}`

## 5. `crypto/Quorum` (152 pts)
- **Hint & Why:** Although 3-of-5 Shamir Secret Sharing hides $f(0)$ from 2 shares, [quorum.py](file:///home/dilip_sahu/shaastra_ctf/crypto/quorum/quorum.py) sampled non-constant coefficients via `1 + secrets.randbelow(255)`, guaranteeing $a_1 \neq 0$ and $a_2 \neq 0$ across 1,080 hourly redeals.
- **Script & Method:** A Python elimination script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/crypto/quorum/solve.py)) precomputed the $GF(2^8)$ multiplication table and, for each of the 32 key bytes, tested all 256 guesses against Meera's (`x=2`) and Kabir's (`x=5`) shares, ruling out any guess implying $a_1 = 0$ or $a_2 = 0$. Each byte reduced to a single valid value, decrypting `vault.enc`.
- **Flag:** `Shaastra{never.zero.is.never.random.c58e}`

## 6. `misc/Torsion` (270 pts)
- **Hint & Why:** [torsion.bf](file:///home/dilip_sahu/shaastra_ctf/misc/torsion/torsion.bf) runs 128 reversible steps mod $251$ on 32 input bytes; its self-modifying multiplier (`g[10][8]`) and operator (`g[11][4]`) depend only on the previous step's output, while the keystream reads unmodified rows.
- **Script & Method:** A Python symbolic tracer first linearized the Befunge loop to extract the exact arithmetic formula. Then [solve.py](file:///home/dilip_sahu/shaastra_ctf/misc/torsion/solve.py) decoded the target from rows 2–3, precomputed the 128 keystream values, inverted all 128 steps in reverse (`k = 127..0`) via modular inverse mod $251$, and verified `Correct!` with [befunge.py](file:///home/dilip_sahu/shaastra_ctf/misc/torsion/befunge.py).
- **Flag:** `Shaastra{s3lf_r3wr1t1ng_0pc0d3s}`

## 7. `misc/Bananino` (154 pts)
- **Hint & Why:** Disassembly (`objdump`) of [bananino](file:///home/dilip_sahu/shaastra_ctf/misc/bananino/bananino) showed a 12-character `[A-Z0-9]` license check enforcing `(3*k[i] + k[i+1]) & 0xff == rodata[0x2020+i]` and `XOR(k) == 0x09`. Fixing `k[0]` uniquely determines `k[1..11]`.
- **Script & Method:** A Python keygen script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/misc/bananino/solve.py)) read the target bytes at `0x2020`, enumerated the 36 valid characters for `k[0]`, recovered `R3V3RS3M4NGO`, and piped it to `./bananino` via `subprocess` to print the flag.
- **Flag:** `Shaastra{k3y_g3n_m4k3s_m3_d1zzy}`

## 8. `osint/Judgment Day` (162 pts)
- **Hint & Why:** [resume.pdf](file:///home/dilip_sahu/shaastra_ctf/osint/judgment_day/resume.pdf) linked to `github.com/Dave-Synthmort` and gave his birth date (`29 Aug 1997`). Repo `genesis` had `vault.py` (`DDMMYYYY` key) and a closed PR (`pulls/1`) whose deleted branch `local-config` remained accessible through GitHub's commits API.
- **Script & Method:** Python and `curl` queries against GitHub's events and PR commits APIs recovered the deleted `.env` containing `TECHCOM_RELEASE_KEY=sealed:...`. [solve.py](file:///home/dilip_sahu/shaastra_ctf/osint/judgment_day/solve.py) re-implemented `PBKDF2-SHA256` + SHA-256 CTR + HMAC decryption with key `29081997`.
- **Flag:** `Shaastra{end.of.the.world.secret}`

## 9. `web/Laggy Tetris` (318 pts)
- **Hint & Why:** [main.rs](file:///home/dilip_sahu/shaastra_ctf/web/laggy_tetris/laggy-tetris/server/src/main.rs) and [lib.rs](file:///home/dilip_sahu/shaastra_ctf/web/laggy_tetris/laggy-tetris/engine/src/lib.rs) revealed `/api/start` leaks four 52-bit `xorshift128+` outputs (`scores`), exposing 208 bits for a 128-bit PRNG state.
- **Script & Method:** A Python Z3 + heuristic solver ([solve.py](file:///home/dilip_sahu/shaastra_ctf/web/laggy_tetris/solve.py)) solved the 128-bit `xorshift128+` state with Z3 `BitVec(64)`, verified it against `deal`, planned a 50-line win in 8 windows using a Python port of the Rust engine + Pierre Dellacherie scoring, waited out the lag windows, and posted to `/api/play`.
- **Flag:** `Shaastra{n3v3r_g0nn4_g1v3_y0u_4n_I_p13c3}`

## 10. `pwn/DYnasty` (222 pts)
- **Hint & Why:** Disassembly of [DYnasty](file:///home/dilip_sahu/shaastra_ctf/pwn/dynasty/DYnasty) (`objdump`, `checksec`) showed PIE enabled, no stack canary, a `printf(buf)` format string bug, and an unbounded `scanf("%s", buf)` overflow in `_Z4vulnv`, plus a win function `_Z2pfv` (`0x1169`).
- **Script & Method:** A Python `socket` script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/pwn/dynasty/solve.py)) sent `%15$p` on the first input to leak `main+9` (`0x120c`) and compute `pie_base`, then overflowed 72 bytes + `ret` gadget (`0x117e`) + `_Z2pfv` (`0x1169`) on the second input.
- **Flag:** `Shaastra{th3_n0rth_r3m3mb3rs_3v3ry_r3turn_4ddr3ss}`

## 11. `web/404` (195 pts)
- **Hint & Why:** [index.html](file:///home/dilip_sahu/shaastra_ctf/web/404/index.html) and [triage.js](file:///home/dilip_sahu/shaastra_ctf/web/404/triage.js) showed `POST /api/report` builds raw JSON unescaped, allowing duplicate-key JSON injection (`hi","visibility":"internal`) to escalate to `staff.vault` (`X-Vault`). Unlocking `/api/vault/unhide` required calling `/api/vault/ruin` on two teams.
- **Script & Method:** A Python `requests` script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/web/404/solve.py)) authenticated with `X-Team-Token`, injected `"visibility":"internal"` to obtain `X-Vault`, ruined two unruined teams from `/api/vault/snapshot`, and called `POST /api/vault/unhide`.
- **Flag:** `Shaastra{th353_4r3_n0t_th3_p4g3s_y0u_4r3_l00k1ng_f0r}`

## 12. `web/Aetherion Dynamics` (182 pts)
- **Hint & Why:** The prompt hinted at leftover developer features; endpoint probing hit `/graphql` with introspection enabled, exposing `updateMetadata` (whitelisting `debug_mode`), `promoteToManager` ("Manager or in Debug Mode"), and `companySecret`.
- **Script & Method:** A Python `requests.Session` script ([solve.py](file:///home/dilip_sahu/shaastra_ctf/web/aetherion_dynamics/solve.py)) executed three GraphQL calls: set `debug_mode: true` via `updateMetadata`, called `promoteToManager`, and queried `companySecret`.
- **Flag:** `Shaastra{Wh1ch_D3v_L3ft_D3bug_M0d3_F1r3_H1m}`

## 13. `osint/Every Clue Counts` (136 pts — In Progress / Unverified)
- **Hint & Why:** `"Expect More. Pay Less"` identifies Target, and `Rec#: 0-1375-0044-9281` combined with winter items (`Winter Gloves, Lip Balm, Deep Moisturizer`) pointed to store `T-1375` (`Mpls Nicollet Mall`, `900 Nicollet Mall, Minneapolis, MN`).
- **Script & Method:** Python scripts queried Target's `store_location_v1` API (`redsky.target.com`) for all 1–4 digit substrings of `0137500449281` and reverse-geocoded `900 Nicollet Mall` via OpenStreetMap Nominatim (`Target Plaza III` / `Target Plaza South`).
- **Status:** `Shaastra{NICOLLET_MALL}` and `Shaastra{MPLS_NICOLLET_MALL}` were rejected; remaining candidates (`TARGET_PLAZA`, `TARGET_PLAZA_SOUTH`, `TARGET_PLAZA_III`, etc.) were not verified against the scoreboard.

## 14. Additional Workspace Artifacts (Pre-existing / Investigative)
- **`pwn` (`34.14.161.157:5001`) — [solve_pwn.py](file:///home/dilip_sahu/shaastra_ctf/solve_pwn.py):** Python `socket` script sending 76-byte padding + little-endian `1337` (`0x539`) to overwrite an `access_level` stack variable and scan the response for `Shaastra{...}` (not executed/logged in `flags.txt` in this session).
- **`web` (`34.14.161.157:8084`) — [solve.py](file:///home/dilip_sahu/shaastra_ctf/solve.py):** Python `requests` + `BeautifulSoup` script testing MD5 `0e...` magic-hash password candidates (`240610708`, `QNKCDZO`, `aabg7XSs`, `aabC9RqS`) against a PHP login form (no flag logged in `flags.txt` in this session).
- **`forensics` (`disk_image.img` / `recovered/`) — [recover_files.py](file:///home/dilip_sahu/shaastra_ctf/recover_files.py):** Python disk/ext4 inspection and file recovery scripts extracting user files into `/work/recovered/`, including `recovered/Pictures/flag` (HEIF image) and `flag_thumb.jpg` (no flag extracted/logged in `flags.txt` in this session).
