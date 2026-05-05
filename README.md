# Where's Waldo? - Deep Learning Object Detection

Ez a projekt egy konvolúciós neurális hálón alapuló objektum-detektort valósít meg, amely képes azonosítani "Vilit" (Waldo) képeken.

## 🧠 A Megközelítés
Mivel a komplex képeken Vili mérete elenyésző, a feladatot **patch-alapú klasszifikációra** bontottam:
1.  **Modell:** Egy ImageNet-en előtanított **MobileNet v2** hálót használtam feature extractor-ként.
2.  **Tanítás:** Szintetikus adatgenerálással hoztam létre pozitív (Vilit tartalmazó) és negatív tanító példákat.
3.  **Detekció:** A nagyméretű képeket csúszóablakos (sliding window) módszerrel részletekre bontottam, majd a hálóval osztályoztam őket.

## 🛠️ Technikai Eszköztár
*   **PyTorch**: Modellépítés és Transfer Learning.
*   **Torchvision**: Előtanított modellek és képtranszformációk.
*   **Pillow & Scikit-image**: Komplex képfeldolgozási műveletek.
*   **Matplotlib**: Bounding box-ok vizualizálása a találatok köré.

## 🚀 Főbb Megoldások a kódban
- **Egyedi Dataset osztály**: Rugalmas adatkezelés a szintetikus képekhez.
- **Transfer Learning**: A MobileNet v2 utolsó rétegének cseréje bináris klasszifikációra.
- **Képfeldolgozási Pipeline**: RGBA csatornák kezelése és maszkolás a fejek kivágásakor.

## 📂 Releváns Fájlok
*   `Waldo.ipynb`: A detektor teljes implementációja.
*   `waldo/`: A tanításhoz használt kivágott minták és tesztképek.
