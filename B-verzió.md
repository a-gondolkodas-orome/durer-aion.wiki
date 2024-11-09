Így kell feltölteni a kecskepornót. NE random küldözgesd ide-oda, mert Laci S3 bucketje, és publikus elérésű! (feltöltésre, legalábbis)

```
<form action="https://durer-d4ee5dcab098f3d6755c03070e1a71bf.s3.eu-central-1.amazonaws.com/" method="post" enctype="multipart/form-data">
        <input name="key" type="hidden" value="test">
        <input type="file" name="file">
        <input type="submit">
</form>
```

Máshogy is lehet, automatizálva, háttérbe tenni ezeket a cuccokat. Alternatíva, hogy minden field hidden, és a submit gomb mindig elküldi a hidden field állapotát.

Jó lenne, ha benne lenne bármi hasznos adat (pl. belépési kód) az URL-ben (`key`), és valami random adat (ha újra megnyitják, ídéká)

## S3 storage

```
{
	"Sid": "TitokAccess",
	"Effect": "Allow",
	"Principal": "*",
	"Action": "s3:PutObject",
	"Resource": "arn:aws:s3:::<BUCKETNAME>/<FOLDER>/**"
 },
```