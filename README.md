# Zahid Clay & Slate - demo website

Ye Zahid Clay & Slate ki website hai jo dukaan ka poora rate list dikhata hai. Rates Zahid ke catalogue se liye hain. Poora site ek hi file me hai: `index.html`, aur GitHub Pages par live hai.

Abhi 64 items hain, 6 category me: Slate pencils, Nakumatt, Clay, Shale stone / raw stone, Combos aur parcels, Shapes.

## Rate ya naam kaise badlein

`index.html` kholiye aur us item ka block dhoondhiye. Har item aisa dikhta hai:

```html
<li class="card" data-cat="C">
  <h3>Punjab mitti</h3>
  <p class="det">1 kg</p>
  <p class="price"><span class="sp">&#8377;199</span> <s>&#8377;389</s></p>
  ...
</li>
```

- `sp` wala rate bikri ka rate hai, `<s>` wala MRP (struck-through).
- `data-cat` se category tay hoti hai: `S` Slate pencils, `N` Nakumatt, `C` Clay, `R` Shale stone, `P` Combos aur parcels, `H` Shapes.

## Naya item kaise jodein

Ek poora `<li class="card"> ... </li>` block copy karke niche paste kar dijiye, phir naam, detail, rate, MRP aur `data-cat` badal dijiye. Upar "Sab (64)" wale button me number bhi badha dijiye.

## Aasan tarika (items.txt)

Repo me `items.txt` aur `build.py` bhi hain. `items.txt` me ek line = ek item:

```
C|Punjab mitti||199|389
```

Yani: category | naam | chhoti detail | bikri rate | MRP. Isme line badal kar ya jod kar, computer par `python3 build.py` chalane se `index.html` naya ban jata hai. Poora catalogue isi tarah manage ho sakta hai.

## Photo kaise lagayein

Abhi har item par "Photo" wala khali box hai. Photo ho jaye to:

1. Photo repo me `photo/` folder me daaliye (jaise `photo/punjab-mitti.jpg`).
2. `index.html` me us item ki line:

```html
<div class="ph" role="img" aria-label="Punjab mitti ki photo - abhi placeholder">Photo</div>
```

isse badal dijiye:

```html
<img src="photo/punjab-mitti.jpg" alt="Punjab mitti" style="width:100%;border-radius:10px">
```

## WhatsApp number

Site par Zahid ka number lagaya hua hai: `917697832969`. Number badalna ho to har jagah (har "Order karo" button aur footer) isko naye number se badal dijiye - desh code ke saath, bina `+` ya space ke.

## Pata aur samay

Footer me pata `Shop: Mandsaur, Madhya Pradesh` likha hai aur samay ki line hai - badalna ho to wahi badal dijiye.

## Aage kya ho sakta hai

- Asli product photos
- Stock (kitna bacha hai) dikhana
- Order form - naam, pata, quantity
- UPI QR / online payment
- Delivery charge aur area
- Apna domain (jaise zahidclay.in)
