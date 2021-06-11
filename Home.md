
***
# Bike Sharing Projekt
## Analýza reálných dat firmy Just Eat Cycles

Cílem práce bylo s využitím knihoven Pythonu projít dataset a aplikovat základní deskriptivní statistiku, 
zodpovědět na otázky:

* jaký je průběh poptávky
* co stojí za cyklem poptávky
* jak počasí ovlivňuje poptávku
* jaký je průběh poptávky o víkendu vs. pracovní den



`# spoctu prumer mezi vypujckami za vsechny stanice, take prumerny pocet vypujcek 
prumer_mezi_vypujckami = popis_stanic['prum_v_min'].mean()
prumer_poctu_vypujcek = popis_stanic['pocet_vypujcek'].mean()
mnozstvi_vypujcek = popis_stanic['pocet_vypujcek']
prumerny_cas_mezi_vypujckami = popis_stanic['prum_v_min']
# zobrazim graficky situaci prumernych casu a prumernych mnozstvi vypujcek
fig, ax = plt.subplots(figsize=(10,6))

ax.scatter(mnozstvi_vypujcek, prumerny_cas_mezi_vypujckami, c='g', s=5)

ax.axvline(prumer_poctu_vypujcek, color='red', linewidth=2, label='Prumer vypujcek')
ax.axhline(prumer_mezi_vypujckami, color='darkorange', linewidth=2, label='Prumer casu mezi vypujckami')
ax.legend()
ax.set_title("Aktivni vs. neaktivni stanice", fontsize=20)
ax.set_xlabel("Pocet vypujcek")
ax.set_ylabel("Prumerny cas mezi vypujckami v min")

plt.tight_layout()`

