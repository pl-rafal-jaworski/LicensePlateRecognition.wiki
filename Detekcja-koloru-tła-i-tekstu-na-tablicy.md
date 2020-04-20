Kolor tła tablicy oraz tekstu wyznaczany jest przy pomocny biblioteki Open CV i operacji na histogramach. Funkcja wyznaczająca kolory otrzymuje gotowe zdjęcie tablicy. Następnie zmniejsza dynamikę kolorów, korzysta z **Algorytmu centroidów (k-means clustering)** i tworzy histogram najczęściej występujących kolorów w obrazie. Ze względu na to że mamy zdjęcie samej tablicy, największą część obrazu będzie zajmowało tło tablicy, stąd też kolor tła będzie najczęściej powtarzającym się kolorem. Drugim najczęściej powtarzającym się kolorem w obrazie jest w największej ilości przypadków kolor tekstu na tablicy. Stąd też pobierając drugi najczęstszy kolor ze zdjęcia można otrzymać kolor tekstu na tablicy.

![Histogram](https://i.imgur.com/Jy7hATf.png)

_Rys. Przykład tablicy z jej histogramem_

![Histogram2](https://i.imgur.com/CkuNTpp.png)

_Rys. Przykład innej tablicy z jej histogramem_

Przy opracowywaniu kodu, wzorowano się na artykule:

_https://code.likeagirl.io/finding-dominant-colour-on-an-image-b4e075f98097_