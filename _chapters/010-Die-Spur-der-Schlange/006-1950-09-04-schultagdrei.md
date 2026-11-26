---
title: '04.09.1950: — '
slug: eintrag-006
abstract: —
date: 1950-09-04
---

---

**Donnerstag, der 4. September 1950, 21:50 Uhr, Ravenclaw-Schlafsaal, Hogwarts.**

---

Liebe Emma,

<div style="display: flex; align-items: center; justify-content: flex-start;">
  <span style="text-decoration: line-through;">ich bin heute gestorben.</span>
  <span class="tintenfleck-wrapper">
    <img src="assets/images/general/spot3s.webp" alt="Tintenflecken dunkel" class="tintenfleck-bild tintenfleck-dark-img">
    <img src="assets/images/general/spot3w.webp" alt="Tintenflecken weiss" class="tintenfleck-bild tintenfleck-light-img">
  </span>
</div>

nein, das bin ich offensichtlich nicht. Sonst könnte ich dir ja nicht schreiben. Das ist doch lächerlich. Tote Mädchen schreiben nicht. Tote Mädchen liegen kalt und stumm unter der Erde. Ich sitze jedoch in meinem warmen Bett.

~~ich bin heute *fast* gestorben.~~

~~ich wurde angegriffen~~  

~~So viel Blut. Aber es ist weg. Prof. Murtel~~

ich bin müde. Klara kam gerade zur Tür herein.

---


<style>
  .tintenfleck-wrapper {
    /* Die Breite MUSS in den Rahmen! */
    width: 3%;
    /* Ein kleiner Abstand zum Strich */
    margin-left: -2px;
  }

  .tintenfleck-bild {
    /* Das Bild füllt den 20%-Rahmen nun komplett aus */
    width: 100%;
    height: auto;
    display: block;
    /* NEU: Die Positionierung für die Feinjustierung */
  position: relative;
  top: 0 px; /* -3 Schiebt das Bild um 3 Pixel nach oben. */
}

      /* Standardmäßig (für das weiße und Sepia-Theme): Das weiße Bild verstecken */
      .tintenfleck-light-img {
        display: none;
      }

      /* Nur im Midnight-Theme: Dunkles Bild verstecken, weißes Bild anzeigen */
      .book.color-theme-2 .tintenfleck-dark-img {
        display: none;
      }

      .book.color-theme-2 .tintenfleck-light-img {
        display: inline-block;
      }


/* Tränenoptik */
  .strike-container {
    position: relative;
    display: inline-block;
  }

  /* Der verblurte Text */
  .blur-text {
    filter: blur(1.9px);
    display: inline-block;
  }

  /* Die scharfe Linie zum Durchstreichen */
  .strike-container::after {
    content: "";
    position: absolute;
    left: 0;
    top: 50%;
    width: 100%;
    height: 2px;
    background-color: currentColor; /* farbangepasst und scharf */
    z-index: 10;
    transform: rotate(-0.5deg); /* Ein Hauch von "manuell durchgestrichen" */
  }
</style>

<!-- --- Lesezeichen & Bleistift-Fortschrittsbalken --- -->
<style>
  /* 1. Der Fortschrittsbalken am unteren Rand */
    .progress-container {
      position: fixed;
      bottom: 5px;

      /* Left und Width werden jetzt dynamisch per JavaScript gesetzt! */

      height: 12px;
      z-index: 9999;
      pointer-events: none;

      /* Design */
      background: rgba(128, 128, 128, 0.15);
      backdrop-filter: blur(6px);
      -webkit-backdrop-filter: blur(6px);
      color: currentColor;
      border: 2px solid currentColor;
      border-radius: 255px 25px 225px 25px/25px 225px 25px 255px;
      box-shadow: 4px 6px 15px rgba(0, 0, 0, 0.15);
      overflow: hidden;
    }

  .progress-bar {
    height: 100%;
    width: 0%;
    background-color: currentColor;
    opacity: 0.85;
    transition: width 0.1s ease-out;
  }

  /* 2. Die runden Lesezeichen-Buttons rechts am Rand */
  .bookmark-widget {
    position: fixed;
    bottom: 20px;
    right: 10px;
    z-index: 1000;
    display: flex;
    flex-direction: column;
    gap: 12px;
  }

  .bookmark-widget .btn {
    width: 45px;
    height: 45px;
    padding: 0;
    display: flex;
    justify-content: center;
    align-items: center;

    /* Der Milchglas-Effekt (Frosted Glass) */
    background-color: rgba(128, 128, 128, 0.15);
    backdrop-filter: blur(6px);
    -webkit-backdrop-filter: blur(6px);

    /* Passt sich vollautomatisch der Schriftfarbe des aktuellen Themes an */
    color: currentColor;
    border: 2px solid currentColor;

    border-radius: 50%;
    cursor: pointer;
    font-size: 20px;
    box-shadow: 2px 2px 5px rgba(0,0,0,0.1);
  }

  .bookmark-widget .btn:hover {
    background-color: rgba(128, 128, 128, 0.3); /* Wird beim Antippen minimal sichtbarer */
  }
</style>

<div class="progress-container">
  <div class="progress-bar" id="myBar"></div>
</div>

<div id="bookmark-container" class="bookmark-widget">
  <button id="save-bookmark" class="btn" title="Lesezeichen setzen">🔖</button>
  <button id="load-bookmark" class="btn" style="display: none;" title="Zum Lesezeichen springen">📖</button>
  <button id="delete-bookmark" class="btn" style="display: none;" title="Lesezeichen löschen">🗑️</button>
</div>

<!-- Die Logik für Balken und Speichern -->
<script>
document.addEventListener("DOMContentLoaded", function() {

  // --- A. Lesezeichen-Logik ---
    const saveBtn = document.getElementById("save-bookmark");
    const loadBtn = document.getElementById("load-bookmark");
    const deleteBtn = document.getElementById("delete-bookmark");

    // Generiert für jedes Kapitel einen eigenen Schlüssel
    const pageKey = "bookmark-" + window.location.pathname;

    // Prüft, ob es für dieses Kapitel schon ein Lesezeichen gibt
    const savedPosition = localStorage.getItem(pageKey);
    if (savedPosition) {
      loadBtn.style.display = "inline-block";
      deleteBtn.style.display = "inline-block";
    }

    // Was passiert beim Speichern
    saveBtn.addEventListener("click", function() {
      localStorage.setItem(pageKey, window.scrollY);
      alert('„Dein Lesezeichen wurde erfolgreich gespeichert!“');
      loadBtn.style.display = "inline-block";
      deleteBtn.style.display = "inline-block";
    });

    // Was passiert beim Laden
    loadBtn.addEventListener("click", function() {
      window.scrollTo({
        top: parseInt(localStorage.getItem(pageKey), 10),
        behavior: "smooth"
      });
    });

    // Was passiert beim Löschen
    deleteBtn.addEventListener("click", function() {
      localStorage.removeItem(pageKey);
      alert('„Das Lesezeichen wurde entfernt.“');
      loadBtn.style.display = "none";
      deleteBtn.style.display = "none";
    });

  // --- B. Fortschrittsbalken-Logik ---
  window.addEventListener('scroll', function() {
    let winScroll = document.body.scrollTop || document.documentElement.scrollTop;
    let height = document.documentElement.scrollHeight - document.documentElement.clientHeight;

    // Berechnet die Prozente
    let scrolled = (winScroll / height) * 100;

    // Verhindert, dass der Balken über den Rand hinauswächst (z.B. bei Handys)
    if (scrolled > 100) scrolled = 100;
    if (scrolled < 0) scrolled = 0;

    // Zeichnet den Balken
    document.getElementById("myBar").style.width = scrolled + "%";
  });
  // --- C. Fortschrittsbalken exakt an die Textbox anpassen ---
  // HIER BITTE DEN KLASSENNAMEN DEINER TEXTBOX EINTRAGEN (z.B. .content oder .story-container)
  const textBox = document.querySelector('.markdown-section');
  const progressContainer = document.querySelector('.progress-container');

  function matchProgressToTextBox() {
    if (textBox && progressContainer) {
      const rect = textBox.getBoundingClientRect();

      // Setzt die Position und Breite des Balkens exakt auf die Werte der Textbox
      progressContainer.style.left = rect.left + 'px';
      progressContainer.style.width = rect.width + 'px';
    }
  }

  // Beim Laden, beim Scrollen und bei Größenänderung des Fensters anpassen
  matchProgressToTextBox();
  window.addEventListener('resize', matchProgressToTextBox);
  window.addEventListener('scroll', matchProgressToTextBox);
});
</script>
