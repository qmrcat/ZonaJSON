# 🔍 Validador JSON

Una eina web autònoma i lleugera per validar, formatar i depurar fitxers JSON amb detecció precisa d'errors.

![Validador JSON](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

## ✨ Característiques

- ✅ **Validació en temps real** - Detecta errors de format JSON instantàniament
- 📍 **Indicació precisa d'errors** - Mostra el número de línia exacte on es troba l'error
- 🎯 **Context de l'error** - Visualitza les línies al voltant de l'error per facilitar la depuració
- 🎨 **Formatador automàtic** - Indenta i formata el JSON correctament amb un sol clic
- 📋 **Copiar al porta-retalls** - Copia el JSON amb un botó
- 📊 **Numeració de línies** - Comptador sincronitzat amb el contingut
- 🎨 **Interfície moderna** - Disseny net i intuïtiu amb degradats i animacions
- 📱 **Responsive** - Funciona perfectament en dispositius mòbils i escriptoris
- 🚀 **100% autònoma** - No requereix connexió a internet ni dependències externes
- 🔒 **Privacitat total** - Tot el processament es fa localment al navegador

## 🚀 Instal·lació

No cal instal·lar res! Simplement:

1. Descarrega el fitxer `validador-json.html`
2. Obre'l amb qualsevol navegador web modern

## 📖 Ús

### Validar JSON

1. Enganxa o escriu el teu JSON al camp de text de l'esquerra
2. Fes clic al botó **"✓ Validar"**
3. El resultat es mostrarà al panell de la dreta:
   - ✅ **JSON vàlid**: Veuràs una vista prèvia formatada
   - ❌ **JSON invàlid**: Veuràs el número de línia de l'error, la descripció i el context

### Formatar JSON

1. Enganxa JSON sense format o mal indentat
2. Fes clic al botó **"✨ Formatar"**
3. El JSON es formatarà automàticament amb la indentació correcta

### Copiar JSON

1. Després de validar o formatar el teu JSON
2. Fes clic al botó **"📋 Copiar"**
3. El contingut es copiarà al porta-retalls

### Netejar

- Fes clic al botó **"🗑️ Netejar"** per esborrar tot el contingut

## 🎯 Exemples

### JSON Vàlid

```json
{
  "nom": "Joan",
  "edat": 30,
  "ciutat": "Barcelona",
  "hobbies": ["programació", "fotografia", "viatges"]
}
```

### Errors Comuns Detectats

#### Coma de més

```json
{
  "nom": "Joan",
  "edat": 30,  ← Error: coma després de l'últim element
}
```

#### Cometes no tancades

```json
{
  "nom: "Joan"  ← Error: falta cometa inicial
}
```

#### Claus sense cometes

```json
{
  nom: "Joan"  ← Error: les claus han d'anar entre cometes
}
```

## 🛠️ Tecnologies Utilitzades

- **HTML5** - Estructura de la pàgina
- **CSS3** - Estils i animacions (Flexbox, Grid, Gradients)
- **JavaScript (Vanilla)** - Lògica de validació i manipulació del DOM
- **API Clipboard** - Funcionalitat de copiar al porta-retalls

## 🌐 Compatibilitat

Funciona en tots els navegadors moderns:

- ✅ Chrome / Edge (versió 90+)
- ✅ Firefox (versió 88+)
- ✅ Safari (versió 14+)
- ✅ Opera (versió 76+)

## 📋 Requisits

- Cap! Només necessites un navegador web modern

## 🔧 Característiques Tècniques

### Detecció d'Errors

El validador detecta:
- Cometes no tancades
- Comes incorrectes (de més o que falten)
- Parèntesis i claudàtors no equilibrats
- Claus sense cometes
- Valors invàlids
- Estructura JSON malformada

### Funcionalitats del TextArea

- **Numeració de línies**: Actualització automàtica en escriure
- **Scroll sincronitzat**: Els números de línia es mouen amb el contingut
- **Suport de Tab**: Insereix dos espais en prémer Tab
- **Resizable**: Pots ajustar l'alçada del camp de text

## 💡 Consells d'Ús

1. **Valida regularment**: Valida el teu JSON durant el desenvolupament per detectar errors aviat
2. **Utilitza el formatador**: Després de validar, formata el JSON per millorar la llegibilitat
3. **Revisa el context**: Si hi ha un error, mira les línies al voltant per entendre el problema
4. **Cometes dobles**: Recorda que JSON només accepta cometes dobles (`"`) per a strings, no cometes simples (`'`)

## 🐛 Solució de Problemes

### El JSON no es copia al porta-retalls

- Assegura't que el teu navegador permeti l'accés al porta-retalls
- Alguns navegadors requereixen HTTPS per utilitzar l'API Clipboard

### Els números de línia no es sincronitzen

- Refresca la pàgina
- Comprova que estàs utilitzant un navegador modern

## 📝 Llicència

Aquest projecte és de lliure ús. Pots modificar-lo i distribuir-lo com vulguis.

## 🤝 Contribucions

Si vols millorar el validador:
1. Modifica el codi
2. Prova els canvis
3. Comparteix les teves millores!

## 📧 Contacte

Si tens preguntes o suggeriments, no dubtis en contactar!

---

**Fet amb ❤️ per a la comunitat de desenvolupadors**