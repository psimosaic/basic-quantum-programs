# PsiMosaic – Quantum Programs

Kolekcija edukativnih kvantnih programa napisanih u Pythonu pomoću [Qiskit](https://www.ibm.com/quantum/qiskit) biblioteke.
Svaki program demonstrira jedan koncept kvantnog računarstva (kvantni gejtovi, superpozicija,
entanglement, kvantni algoritmi) sa vizualizacijom Blohove sfere, dijagrama kola i rezultata merenja.

## Sadržaj

| Tema | Fajlovi |
|------|---------|
| **Osnove i gejtovi** | `Stanja kubita.py`, `Paulijevi gejtovi.py`, `S gejt.py`, `Tofoli gejt.py`, `CP.py`, `X into Z gate.py`, `Z into X gate.py` |
| **Entanglement / teleportacija** | `Entanglement 01.py`, `Kvantna_teleportacija.py` |
| **Algoritmi** | `Dojcov algoritam.py` (Deutsch), `Sorov_algoritam.py` (Shor), `QPE.py` (Quantum Phase Estimation) |
| **Furijeova transformacija** | `QFT.py`, `iQFT.py`, `QFT_Kodiranje_broja_u_fazu.py` |
| **Vežbe** | `Uradi sam.py` |
| **Pomoćna biblioteka** | `quantum_utils_v1.py` (vizualizacija i analiza, koriste je svi programi) |

## Zahtevi

- **Python 3.10** ili noviji
- Zavisnosti navedene u [`requirements.txt`](requirements.txt): `qiskit`, `qiskit-aer`, `numpy`, `matplotlib`, `pylatexenc` (crtanje kola), `seaborn` (qsphere prikaz)

## Instalacija

### Windows (PowerShell)

```powershell
# 1. Kloniraj repozitorijum
git clone <URL-repozitorijuma>
cd "GitHub-PsiMosaic-Quantum Programs"

# 2. Napravi i aktiviraj virtuelno okruženje
python -m venv .venv
.\.venv\Scripts\Activate.ps1

# 3. Instaliraj zavisnosti
pip install -r requirements.txt
```

> Ako PowerShell blokira aktivaciju skripte, jednom pokreni:
> `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned`

### macOS / Linux (bash)

```bash
git clone <URL-repozitorijuma>
cd "GitHub-PsiMosaic-Quantum Programs"

python3 -m venv .venv
source .venv/bin/activate

pip install -r requirements.txt
```

## Pokretanje

Sa aktiviranim virtuelnim okruženjem, pokreni bilo koji program:

```bash
python "Stanja kubita.py"
python "Sorov_algoritam.py"
```

Programi otvaraju matplotlib prozore sa Blohovom sferom, dijagramom kola i histogramom merenja.

### Slova u izlazu (UTF-8)

Programi ispisuju tekst sa slovima (č, ć, ψ, ⟩). Na nekim Windows terminalima
podrazumevano kodiranje konzole (cp1252) ne ume da ih prikaže, pa može da iskoči
`UnicodeEncodeError`. Ako se to desi, uključi UTF-8 izlaz pre pokretanja (jednom po sesiji):

```powershell
$env:PYTHONUTF8 = "1"
```

Na macOS/Linux terminalima je UTF-8 podrazumevan i nije potrebno ništa podešavati.

## Napomena o `quantum_utils_v1.py`

Svi programi uvoze pomoćnu biblioteku sa `import quantum_utils_v1 as q`. Pošto se nalazi u
istom folderu kao i programi, Python je automatski pronalazi pri pokretanju skripte — nije
potrebna dodatna konfiguracija.

## Deaktivacija okruženja

```bash
deactivate
```
