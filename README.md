# Zahid Stationery - demo website

Ye ek demo (sample) page hai jo dukaan ka catalogue dikhata hai. Poora site ek hi file me hai: `index.html`. GitHub Pages par live hai.

## Rate kaise badlein

`index.html` kholiye aur `class="rate"` wali line dhoondhiye. Example:

```html
<p class="rate">&#8377;5 <span>/ piece</span></p>
```

`5` ki jagah naya rate likh dijiye. `&#8377;` matlab rupee ka nishan (₹).

## Naya product kaise jodein

Ek poora `<li class="card"> ... </li>` block copy karke niche chipka dijiye, phir naam, rate aur WhatsApp message badal dijiye.

## Photo kaise lagayein

Abhi har product par "Photo" wala khali box hai. Jab photo ho jaye:

1. Photo ko repo me `photo/` folder me daaliye (jaise `photo/slate-pencil.jpg`).
2. `index.html` me is line ko:

```html
<div class="ph" role="img" aria-label="Slate pencil ki photo - abhi placeholder">Photo</div>
```

isse badal dijiye:

```html
<img src="photo/slate-pencil.jpg" alt="Slate pencil" style="width:100%;border-radius:10px">
```

## WhatsApp number

Site par Zahid ka number lagaya hua hai: `917697832969`. Number badalna ho to har jagah (har "Order karo" button aur footer) isko naye number se badal dijiye - desh code ke saath, bina `+` ya space ke. Jaise `919876543210`.

## Pata aur samay

Footer me `[apna pata yahan likhein]` aur samay ki line badal dijiye.

## Aage kya ho sakta hai

- Apna domain (jaise zahidstationery.in)
- Asli product photos
- Stock (kitna bacha hai) dikhana
- Order form - naam, pata, quantity
- UPI QR / online payment
- Delivery charge aur area

Ye sab add ho sakta hai; pehle simple page se shuru karna theek hai.

## Variants (roasted)

Mitti ke product card par variants ki ek chhoti line hai, jaise:

```html
<p class="variants">Non-roasted &middot; Semi-roasted &middot; Half-roasted &middot; Fully roasted</p>
```

Jo variants chahiye wahi likh dijiye, beech me `&middot;` (chhota dot). Agar kisi variant ka rate alag hai to rate ki jagah "rate WhatsApp par" likh dijiye.

Order ka WhatsApp message bhi `wa.me/...?text=` ke andar hota hai - usme bhi variant ki baat likhi hui hai, chahe to badal dijiye.
