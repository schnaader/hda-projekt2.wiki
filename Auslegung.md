Skizze mit Bezeichnungen:

[[https://github.com/schnaader/hda-projekt2/blob/master/Bilder/Skizze.png]]

Erläuterung der verwendeten Symbole:

[[https://github.com/schnaader/hda-projekt2/blob/master/Bilder/Symbole.gif]]

Unsere Überlegungen führten zu folgenden Erkenntnissen:

- Größeres s' oder kleineres s würden zu einer größeren Differenz zwischen den Referenz- und Messpunkten führen, was unsere Genauigkeit verbessert

Beschränkung:

<a href="https://www.codecogs.com/eqnedit.php?latex=\beta'&space;=&space;\frac{1}{1-s/f'}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\beta'&space;=&space;\frac{1}{1-s/f'}" title="\beta' = \frac{1}{1-s/f'}" /></a>

Paraxiale Formel:

<a href="https://www.codecogs.com/eqnedit.php?latex=\gamma&space;=&space;\frac{\frac{s}{s'}&space;\cdot&space;y_M'&space;-&space;\frac{s}{s'}&space;\cdot&space;y_R'}{\sqrt{(\frac{y_M'}{s'})^2&space;&plus;&space;1}}&space;\cdot&space;\frac{n}{d(n-1)}-\alpha" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\gamma&space;=&space;\frac{\frac{s}{s'}&space;\cdot&space;y_M'&space;-&space;\frac{s}{s'}&space;\cdot&space;y_R'}{\sqrt{(\frac{y_M'}{s'})^2&space;&plus;&space;1}}&space;\cdot&space;\frac{n}{d(n-1)}-\alpha" title="\gamma = \frac{\frac{s}{s'} \cdot y_M' - \frac{s}{s'} \cdot y_R'}{\sqrt{(\frac{y_M'}{s'})^2 + 1}} \cdot \frac{n}{d(n-1)}-\alpha" /></a>

Herleitung:

<a href="https://www.codecogs.com/eqnedit.php?latex=\\&space;(1)\&space;a&space;=&space;\alpha&space;&plus;&space;\gamma&space;\qquad&space;tan(\alpha)&space;=&space;\frac{y_M'}{s'}&space;\Rightarrow&space;\alpha&space;=&space;arctan(\frac{y_M'}{s'})&space;\\\\&space;(2)\&space;\frac{y_R'}{y_R}&space;=&space;\frac{s'}{s}&space;=&space;\frac{y_M'}{y_M}&space;\\\\&space;(3)\&space;y_R&space;=&space;\frac{s}{s'}\cdot&space;y_R'&space;\\\\&space;(4)\&space;y_M&space;=&space;\frac{s}{s'}\cdot&space;y_M'\\&space;\\&space;(5)\&space;\Delta&space;y&space;=&space;y_M&space;-&space;y_R&space;\\\\&space;(6)\&space;\frac{V}{\Delta&space;y}&space;=&space;cos(\alpha)&space;\Rightarrow&space;V&space;=&space;cos(\alpha)&space;\cdot&space;(y_M&space;-&space;y_R)&space;\\\\" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\\&space;(1)\&space;a&space;=&space;\alpha&space;&plus;&space;\gamma&space;\qquad&space;tan(\alpha)&space;=&space;\frac{y_M'}{s'}&space;\Rightarrow&space;\alpha&space;=&space;arctan(\frac{y_M'}{s'})&space;\\\\&space;(2)\&space;\frac{y_R'}{y_R}&space;=&space;\frac{s'}{s}&space;=&space;\frac{y_M'}{y_M}&space;\\\\&space;(3)\&space;y_R&space;=&space;\frac{s}{s'}\cdot&space;y_R'&space;\\\\&space;(4)\&space;y_M&space;=&space;\frac{s}{s'}\cdot&space;y_M'\\&space;\\&space;(5)\&space;\Delta&space;y&space;=&space;y_M&space;-&space;y_R&space;\\\\&space;(6)\&space;\frac{V}{\Delta&space;y}&space;=&space;cos(\alpha)&space;\Rightarrow&space;V&space;=&space;cos(\alpha)&space;\cdot&space;(y_M&space;-&space;y_R)&space;\\\\" title="\\ (1)\ a = \alpha + \gamma \qquad tan(\alpha) = \frac{y_M'}{s'} \Rightarrow \alpha = arctan(\frac{y_M'}{s'}) \\\\ (2)\ \frac{y_R'}{y_R} = \frac{s'}{s} = \frac{y_M'}{y_M} \\\\ (3)\ y_R = \frac{s}{s'}\cdot y_R' \\\\ (4)\ y_M = \frac{s}{s'}\cdot y_M'\\ \\ (5)\ \Delta y = y_M - y_R \\\\ (6)\ \frac{V}{\Delta y} = cos(\alpha) \Rightarrow V = cos(\alpha) \cdot (y_M - y_R) \\\\" /></a>

Aus dem Vademecum S.13:

<a href="https://www.codecogs.com/eqnedit.php?latex=(7)\&space;V&space;=&space;d&space;\left(sin(a)&space;-&space;\frac{cos(a)sin(a)}{\sqrt{n^2&space;-&space;sin(a)^2}}&space;\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(7)\&space;V&space;=&space;d&space;\left(sin(a)&space;-&space;\frac{cos(a)sin(a)}{\sqrt{n^2&space;-&space;sin(a)^2}}&space;\right)" title="(7)\ V = d \left(sin(a) - \frac{cos(a)sin(a)}{\sqrt{n^2 - sin(a)^2}} \right)" /></a>

Aus (6), (1), (3) und (4) folgt:

<a href="https://www.codecogs.com/eqnedit.php?latex=(8)\&space;cos\left(arctan\left(\frac{y_M'}{s'}\right)\right)&space;\cdot&space;\left(\frac{s}{s'}&space;\cdot&space;y_M'&space;-&space;\frac{s}{s'}&space;\cdot&space;y_R'&space;\right)&space;=&space;d&space;\left(sin(a)&space;-&space;\frac{cos(a)sin(a)}{\sqrt{n^2&space;-&space;sin(a)^2}}&space;\right)" target="_blank"><img src="https://latex.codecogs.com/gif.latex?(8)\&space;cos\left(arctan\left(\frac{y_M'}{s'}\right)\right)&space;\cdot&space;\left(\frac{s}{s'}&space;\cdot&space;y_M'&space;-&space;\frac{s}{s'}&space;\cdot&space;y_R'&space;\right)&space;=&space;d&space;\left(sin(a)&space;-&space;\frac{cos(a)sin(a)}{\sqrt{n^2&space;-&space;sin(a)^2}}&space;\right)" title="(8)\ cos\left(arctan\left(\frac{y_M'}{s'}\right)\right) \cdot \left(\frac{s}{s'} \cdot y_M' - \frac{s}{s'} \cdot y_R' \right) = d \left(sin(a) - \frac{cos(a)sin(a)}{\sqrt{n^2 - sin(a)^2}} \right)" /></a>

Diese Formel müsste nun nach a umgestellt werden. Da dies aber nicht ohne weiteres möglich ist, wurde die paraxiale Näherung verwendet.

<a href="https://www.codecogs.com/eqnedit.php?latex=\\&space;(9)\&space;cos(arctan(x))&space;=&space;\frac{1}{\sqrt{x^2&plus;1}}&space;\\\\&space;(10)\&space;\frac{1}{\sqrt{\left(\frac{y_M'}{s'}\right)^2&plus;1}}&space;\cdot&space;\left(&space;\frac{s}{s'}&space;\cdot&space;y_M'&space;-&space;\frac{s}{s'}&space;\cdot&space;y_R'&space;\right&space;)&space;=&space;d&space;\cdot&space;a&space;\cdot&space;\frac{n-1}{n}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\\&space;(9)\&space;cos(arctan(x))&space;=&space;\frac{1}{\sqrt{x^2&plus;1}}&space;\\\\&space;(10)\&space;\frac{1}{\sqrt{\left(\frac{y_M'}{s'}\right)^2&plus;1}}&space;\cdot&space;\left(&space;\frac{s}{s'}&space;\cdot&space;y_M'&space;-&space;\frac{s}{s'}&space;\cdot&space;y_R'&space;\right&space;)&space;=&space;d&space;\cdot&space;a&space;\cdot&space;\frac{n-1}{n}" title="\\ (9)\ cos(arctan(x)) = \frac{1}{\sqrt{x^2+1}} \\\\ (10)\ \frac{1}{\sqrt{\left(\frac{y_M'}{s'}\right)^2+1}} \cdot \left( \frac{s}{s'} \cdot y_M' - \frac{s}{s'} \cdot y_R' \right ) = d \cdot a \cdot \frac{n-1}{n}" /></a>