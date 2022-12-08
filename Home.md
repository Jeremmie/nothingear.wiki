# Site factice Nothing Ears



### 🎯 but: 

Créer un site Onepage incluant plusieurs éléments interactifs. Pour ce site (**fictif** et à but **d'exercice**), nous avons décidé de prendre la marque [Nothing](https://nothing.tech/), plus spécialement les [Nothing ear](https://ch.nothing.tech/products/ear-stick).



### 📌 techique:

Le site doit inclure:

- [ ] un slider
- [ ] retoucher les vidéos
- [ ] un menu full screen
- [ ] de l’interactivité au scroll
- [ ] une interaction libre (idée: three.js)



### Rendu:

Vous présenterez vos projets à la classe lors de la semaine du rendu, lejeudi 15décembre. La présentation durera en tout 10 min (7min de présentation + 3 min dequestions).



```mermaid
classDiagram
      header <|-- Menu_burger
      header <|-- Page_principale
      Page_principale <|-- Video_scroll

      header : permet d'ouvrir le menu burger
			
      class Menu_burger{
          - choix des produits
          - liens non clickable
      }
      
      class Page_principale{
          - texte
      }
      
      class Video_scroll{
      	- Vidéo qui se joue au scroll. Mélange texte et image
      }
```


