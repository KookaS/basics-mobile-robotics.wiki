Welcome to the basics-mobile-robotics wiki!
Image processing ------------------------------------------------------------

Packages:
!pip install opencv-python tqdm matplotlib numpy ipywidgets
!jupyter nbextension enable --py widgetsnbextension

Importer les librairies:
import cv2
import matplotlib.pyplot as plt

Filtre l'image (obtenir les bords):
img = cv2.imread('images/SanFrancisco.jpg', cv2.IMREAD_GRAYSCALE)
canny_img = cv2.Canny(filtered_img, 60, 120)
plt.imshow(canny_img, cmap='gray');
plt.title('Canny'); plt.axis('off');

Pseudocode:
importer l'image

Commander Thymio ------------------------------------------------------------------

