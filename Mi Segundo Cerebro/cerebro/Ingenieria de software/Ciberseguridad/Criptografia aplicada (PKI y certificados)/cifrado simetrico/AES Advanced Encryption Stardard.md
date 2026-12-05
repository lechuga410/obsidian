es un algoritmo de cifrado simétrico utilizado para proteger información digital 
quienes no tiene la clave secreta solo ven contenido ilegible 

que significa AES-XXX
en numero representa el tamaño de la clave criptográfica, medido en bits


| Version | Tamaño de la clave |
| ------- | ------------------ |
| AES-128 | 128 bits           |
| AES-192 | 192 bits           |
| AES-256 | 256 bits           |
AES procesa la información en bloques de de bits

por ejemplo si tiene un documento de 1 MB AES no lo cifra como una única operación gigante: procesa múltiples bloques 

AES usa cuatro operaciones fundamenteales


| SubBytes    | sustituye los bytes mediante una tabla matemática S-BOX       |
| ----------- | ------------------------------------------------------------- |
| ShiftRows   | desplaza las filas de datos                                   |
| MixColumns  | Mezcla matemáticamente los bytes de cada columna              |
| AddRoundKey | combina los datos con una clave derivada de la clave original |

estas  operaciones se repiten en varias rondas 

| Version | ronda     |
| ------- | --------- |
| AES-128 | 10 rondas |
| AES-192 | 12 rondas |
| AES-256 | 14 rondas |
es resultado es información que no guarda información reconocible con la información original


> [!que tan difícil es romper AES-256] 
> AES-256 tiene 2 elevado a 256, posibles claves diferentes eso da aproximadamente **116 quattuorvigintillones** de combionaciones

#IDS 
[[Cifrado simetrico]]