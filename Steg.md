---
layout: default
title: Merry Christmas & Happy New Year 2027
permalink: /Steg.html
---

# Merry Christmas & Happy New Year 2027

![การ์ดอวยพรปีใหม่จากจักรพรรดิและเพื่อน ๆ](./Jakkapat_Christmas_NY2027.png)

[ดาวน์โหลดภาพ PNG ต้นฉบับ](./Jakkapat_Christmas_NY2027.png) · [เปิดเครื่องมือ Stylesuxx](https://stylesuxx.github.io/steganography/)

<button type="button" id="decode-card">ถอดข้อความภาษาไทยจากการ์ด</button>
<pre aria-live="polite" id="message" style="white-space:pre-wrap"></pre>

<script>
document.getElementById('decode-card').onclick = async function () {
  const output = document.getElementById('message');
  try {
    const image = new Image();
    image.src = './Jakkapat_Christmas_NY2027.png';
    await image.decode();
    const canvas = document.createElement('canvas');
    canvas.width = image.naturalWidth;
    canvas.height = 1;
    const ctx = canvas.getContext('2d');
    ctx.drawImage(image, 0, 0);
    const pixels = ctx.getImageData(0, 0, canvas.width, 1).data;
    let text = '', byte = 0, bits = 0;
    for (let i = 0; i < pixels.length; i++) {
      if (i % 4 === 3) continue;
      byte = (byte << 1) | (pixels[i] & 1);
      if (++bits === 8) {
        if (byte === 0) break;
        text += String.fromCharCode(byte);
        byte = bits = 0;
      }
    }
    const [author, id, field] = text.split('\n');
    if (!field.startsWith('TH-UTF8: ')) throw Error();
    const bytes = Uint8Array.from(atob(field.slice(9)), ch => ch.charCodeAt(0));
    output.textContent = [author, id, new TextDecoder('utf-8', {fatal:true}).decode(bytes)].join('\n');
  } catch {
    output.textContent = 'อ่านข้อมูลจากภาพไม่ได้ กรุณาโหลดหน้าใหม่แล้วลองอีกครั้ง';
  }
};
</script>
