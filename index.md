---
layout: default
title: Home
nav_order: 1
description: "Startseite der Chroniken der Schwertküste"
---

# ⚔️ Chroniken der Schwertküste

> 📜 *„Ein Schicksal, geschmiedet im Schatten alter Legenden. Wer die Tiefen der Welt betritt, muss bereit sein, sich ihren Erinnerungen zu stellen.“*

---

## 📍 Aktueller Status
Die Gruppe befindet sich derzeit in **Goldenfields** und will das Anwesen von Valerius untersuchen.

---

## ⚔️ Die Helden

<div class="char-list">

  <div class="char-item">
    <img src="{{ '/assets/images/chars/fiona.jpg' | relative_url }}" alt="Porträt von Fiona" class="char-avatar">
    <div class="char-info">
      <strong>Fiona</strong>
      <span>Human / Ranger - Beast Master</span>
      <p>Aufmerksam, bodenständig und mit den Pfaden der Wildnis bestens vertraut. Fiona liest jede Spur im Unterholz und behält selbst dann einen kühlen Kopf, wenn sich Schatten über den Weg der Gruppe legen.</p>
    </div>
    <div class="tarot-slot">
      <div class="tarot-display" data-card-id="tarot-fiona">
        <img src="{{ '/assets/images/tarot/the-hermit.webp' | relative_url }}" alt="Tarotkarte von Fiona" class="tarot-card">
        <span class="tarot-status">Verfügbar</span>
      </div>
    </div>
  </div>

  <div class="char-item">
    <img src="{{ '/assets/images/chars/ikarus.png' | relative_url }}" alt="Porträt von Ikarus" class="char-avatar">
    <div class="char-info">
      <strong>Ikarus</strong>
      <span>Human / Wizard - War Magic</span>
      <p>Ein scharfsinniger Gelehrter der arkanen Künste, dessen Blick hinter die offensichtliche Fassade der Dinge dringt. Bewaffnet mit Wissen, Schriften und präziser Magie sucht Ikarus nach Antworten in den Rätseln der Schwertküste.</p>
    </div>
    <div class="tarot-slot">
      <div class="tarot-display" data-card-id="tarot-ikarus">
        <img src="{{ '/assets/images/tarot/the-emperor.jpg' | relative_url }}" alt="Tarotkarte von Ikarus" class="tarot-card">
        <span class="tarot-status">Verfügbar</span>
      </div>
    </div>
  </div>

  <div class="char-item">
    <img src="{{ '/assets/images/chars/kyroz.png' | relative_url }}" alt="Porträt von Kyroz" class="char-avatar">
    <div class="char-info">
      <strong>Kyroz</strong>
      <span>Tiefling / Sorcerer - Wild Magic / Bard</span>
      <p>Ein charismatischer Tiefling, durch dessen Adern ungezähmte, feurige Magie pulsiert. Wo andere zögern, greift Kyroz nach den Funken des Arkanen – stets begleitet von einem Hauch von Gefahr und dem Glühen verborgener Macht.</p>
    </div>
    <div class="tarot-slot">
      <div class="tarot-display" data-card-id="tarot-kyroz">
        <img src="{{ '/assets/images/tarot/wheel-of-fortune.webp' | relative_url }}" alt="Tarotkarte von Kyroz" class="tarot-card">
        <span class="tarot-status">Verfügbar</span>
      </div>
    </div>
  </div>

  <div class="char-item">
    <img src="{{ '/assets/images/chars/quintherra.png' | relative_url }}" alt="Porträt von Quintherra" class="char-avatar">
    <div class="char-info">
      <strong>Quintherra</strong>
      <span>Variant Aasimar / Bard - College of Whispers</span>
      <p>Mit himmlischem Erbe, scharfem Verstand und der Macht ihrer Worte lenkt Quintherra nicht nur die Stimmung im Raum, sondern oft auch das Geschick ihrer Gefährten. Ihre Melodien tragen gleichermaßen Trost und verborgene Schärfe in sich.</p>
      <small><em>Porträt mit einem <a href="https://picrew.me/en/image_maker/2141620" target="_blank" rel="noopener noreferrer">Character Creator auf Picrew</a> erstellt</em></small>
    </div>
    <div class="tarot-slot">
      <div class="tarot-display" data-card-id="tarot-quintherra">
        <img src="{{ '/assets/images/tarot/the-fool.jpg' | relative_url }}" alt="Tarotkarte von Quintherra" class="tarot-card">
        <span class="tarot-status">Verfügbar</span>
      </div>
    </div>
  </div>

  <div class="char-item">
    <img src="{{ '/assets/images/chars/zricha.jpg' | relative_url }}" alt="Porträt von Zricha" class="char-avatar">
    <div class="char-info">
      <strong>Zricha</strong>
      <span>Aasimar / Cleric - Light Domain / Wizard</span>
      <p>Gezeichnet von überirdischer Anmut und tiefer Überzeugung wirkt Zricha als leuchtender Anker inmitten der Dunkelheit. Ob im Gebet oder im Gefecht – ihr Glaube verleiht der Gruppe Schutz und neuen Mut.</p>
      <small><em>Porträt gezeichnet von der Spielerin von Zricha (<a href="https://www.instagram.com/_ivy_lvl/" target="_blank" rel="noopener noreferrer">@_ivy_lvl</a>)</em></small>
    </div>
    <div class="tarot-slot">
      <div class="tarot-display" data-card-id="tarot-zricha">
        <img src="{{ '/assets/images/tarot/death.png' | relative_url }}" alt="Tarotkarte von Zricha" class="tarot-card">
        <span class="tarot-status">Verfügbar</span>
      </div>
    </div>
  </div>

</div>

<script>
document.addEventListener('DOMContentLoaded', () => {
  // Hier zentral steuern: 'available' = farbig, 'used' = grau
  const TAROT_STATE = {
    'tarot-fiona': 'available',
    'tarot-ikarus': 'available',
    'tarot-kyroz': 'available',
    'tarot-quintherra': 'available',
    'tarot-zricha': 'available'
  };

  document.querySelectorAll('.tarot-display').forEach((cardEl) => {
    const id = cardEl.dataset.cardId;
    const isUsed = TAROT_STATE[id] === 'used';
    const statusLabel = cardEl.querySelector('.tarot-status');

    cardEl.classList.toggle('is-used', isUsed);
    if (statusLabel) {
      statusLabel.textContent = isUsed ? 'Verwendet' : 'Verfügbar';
    }
  });
});
</script>

---

*Bildnachweis: Das Porträt von Zricha stammt aus der Feder ihrer Spielerin. Die übrigen Charakterporträts wurden mithilfe von KI-Werkzeugen bzw. einem [Character Creator auf Picrew](https://picrew.me/en/image_maker/2141620){:target="_blank" rel="noopener noreferrer"} zur atmosphärischen Darstellung erstellt.*
