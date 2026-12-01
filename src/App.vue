<template>
<div class="app-shell" v-cloak>
  <header class="topbar"><a class="brand" href="#" @click.prevent="goHome"><span class="brand-mark">❄</span><span>snowmates<span class="brand-period">.</span></span></a><div class="top-right"><span class="season-pill"><i></i> THE OFFICE HOLIDAY GAME</span><button class="icon-button" aria-label="Open admin" title="Admin" @click="openAdmin">⚙</button></div></header>
  <main>
    <section v-if="view==='home'" class="home-layout">
      <div class="intro"><div class="eyebrow"><span>✳</span> A LITTLE OFFICE HOLIDAY FUN</div><h1>Eyes on the<br><em>snowman.</em></h1><p class="intro-copy">We borrowed a few pairs of eyes from around the office. Can you tell who's hiding behind each snowman?</p><div class="intro-foot"><span class="avatar-stack"><b>☺</b><b>☻</b><b>☺</b><b>✳</b></span><span>Made for your whole team<br><strong>One guess at a time.</strong></span></div></div>
      <div class="entry-card"><div class="card-snow">❄</div><div class="card-kicker">READY, SNOW?</div><h2>Let's play.</h2><p>First, tell us what to call you.</p><form @submit.prevent="startGame"><label for="player-name">YOUR NAME</label><input id="player-name" v-model.trim="playerName" placeholder="e.g. Jamie Frost" maxlength="48" autocomplete="name" required><p v-if="hasPlayedName" class="duplicate-note">This name has already played. Ask the host if you need help.</p><button class="primary-button" type="submit" :disabled="hasPlayedName">Let’s go <span>→</span></button></form><div class="entry-meta"><span>☃</span> {{ snowmen.length }} snowmen <i>·</i> No peeking at the answers!</div></div>
      <div class="bottom-note">A SMALL GAME FOR A <strong>BIG TEAM SPIRIT</strong><span>✳</span></div>
    </section>
    <section v-else-if="view==='game'" class="game-layout"><div class="game-head"><button class="text-button" @click="confirmExit">← <span>Exit game</span></button><div class="game-title">THE SNOWMATE CHALLENGE <span>✳</span></div><div class="player-chip"><span>☺</span> {{ playerName }}</div></div><div class="progress-area"><div class="progress-label"><span>SNOWMAN <strong>{{ currentIndex+1 }}</strong> <small>OF {{ snowmen.length }}</small></span><span>{{ answeredCount }} ANSWERED</span></div><div class="progress-track"><div class="progress-fill" :style="{width: progress+'%'}"></div></div><div class="dots"><button v-for="(snowman,i) in snowmen" :key="snowman.id" :class="{active:i===currentIndex,done:answers[snowman.id]}" @click="goTo(i)" :aria-label="'Go to snowman '+(i+1)">{{ answers[snowman.id]?'✓':String(i+1).padStart(2,'0') }}</button></div></div>
      <div class="puzzle-wrap"><button class="round-arrow prev" @click="previous" :disabled="currentIndex===0" aria-label="Previous snowman">←</button><article class="puzzle-card"><div class="puzzle-image"><img :src="currentSnowman.image" :alt="'Snowman number '+(currentIndex+1)"><span class="image-tag">WHO'S THAT? <b>✳</b></span></div><div class="puzzle-form"><div class="puzzle-number">MYSTERY PERSON <span>№ {{ String(currentIndex+1).padStart(2,'0') }}</span></div><h2>Those eyes look<br><em>familiar...</em></h2><label :for="'guess-'+currentSnowman.id">WHO DO YOU THINK IT IS?</label><input :id="'guess-'+currentSnowman.id" v-model.trim="answers[currentSnowman.id]" @keydown.enter.prevent="nextOrSubmit" :placeholder="'Name your guess, '+firstName+'…'" maxlength="48"><div class="puzzle-actions"><button class="secondary-button" @click="previous" :disabled="currentIndex===0">← Previous</button><button v-if="currentIndex< snowmen.length-1" class="primary-button" @click="next">Next snowman <span>→</span></button><button v-else class="primary-button" @click="submitGame">Finish game <span>✓</span></button></div></div></article><button class="round-arrow next-arrow" @click="next" :disabled="currentIndex===snowmen.length-1" aria-label="Next snowman">→</button></div><div class="game-foot"><span>TAKE YOUR BEST GUESS. <strong>NO PRESSURE.</strong></span><span>{{ answeredCount }} of {{ snowmen.length }} guesses filled in</span></div></section>
    <section v-else-if="view==='complete'" class="complete-layout"><div class="complete-card"><div class="confetti">✳</div><div class="eyebrow">OFFICIALLY A SNOWMATE</div><h1>Nice work,<br><em>{{ firstName }}.</em></h1><p>Your guesses are tucked away safe and sound. The big reveal is up to the game host!</p><div class="complete-stat"><span>YOUR GAME</span><strong>{{ answeredCount }} <small>/ {{ snowmen.length }} guesses filled in</small></strong></div><button class="primary-button" @click="resetGame">Back to the start <span>↗</span></button><div class="entry-meta">Thanks for playing! Go spread a little cheer.</div></div></section>
    <section v-else-if="view==='admin-login'" class="admin-login"><div class="entry-card admin-card"><div class="card-snow">✳</div><div class="card-kicker">HOST'S CORNER</div><h2>Admin access</h2><p>Enter the host password to see scores and submissions.</p><form @submit.prevent="loginAdmin"><label for="admin-password">PASSWORD</label><input id="admin-password" v-model="adminPassword" type="password" placeholder="Your admin password" required><div v-if="adminError" class="error-msg">{{ adminError }}</div><button class="primary-button">Open dashboard <span>→</span></button></form><button class="text-button back-home" @click="goHome">← Back to the game</button></div></section>
    <section v-else-if="view==='admin'" class="admin-layout"><div class="admin-head"><div><div class="eyebrow">✳ THE HOST'S CORNER</div><h1>Game <em>dashboard.</em></h1><p>Every guess, every snowmate, all in one place.</p></div><button class="secondary-button" @click="adminLogout">Lock dashboard <span>↗</span></button></div><div class="admin-stats"><div class="stat-card"><span>PLAYERS</span><strong>{{ submissions.length }}</strong><small>team members played</small></div><div class="stat-card"><span>GUESSES MADE</span><strong>{{ totalGuesses }}</strong><small>across all snowmen</small></div></div><div class="results-card"><div class="results-heading"><div><h2>Player results</h2><p>Select a player to peek at their guesses.</p></div><button class="secondary-button export-button" @click="exportCsv">↓ Export CSV</button></div><div v-if="!submissions.length" class="empty-results"><span>☃</span><h3>No players just yet.</h3><p>When your team submits their guesses, they’ll show up here.</p></div><div v-else class="table-scroll"><table><thead><tr><th>PLAYER</th><th>SUBMITTED</th><th>GUESSES</th><th>SCORE</th><th></th></tr></thead><tbody><template v-for="submission in sortedSubmissions" :key="submission.id"><tr class="result-row" @click="toggleDetails(submission.id)"><td><strong class="player-initial">{{ submission.name.charAt(0).toUpperCase() }}</strong><strong>{{ submission.name }}</strong></td><td>{{ formatDate(submission.submittedAt) }}</td><td>{{ Object.values(submission.answers).filter(Boolean).length }} / {{ snowmen.length }} filled</td><td><span class="score-pill">{{ score(submission) }} / {{ snowmen.length }}</span></td><td><button class="expand-button">{{ expanded===submission.id?'−':'+' }}</button></td></tr><tr v-if="expanded===submission.id" class="detail-row"><td colspan="5"><div class="guess-grid"><div v-for="(snowman,i) in snowmen" :key="snowman.id" class="guess-item"><img :src="snowman.image"><div><small>SNOWMAN {{ String(i+1).padStart(2,'0') }}</small><strong>{{ submission.answers[snowman.id]||'— skipped —' }}</strong><span :class="isCorrect(submission,snowman)?'correct':'incorrect'">{{ isCorrect(submission,snowman)?'✓ Correct':'✕ Not quite' }}</span></div></div></div></td></tr></template></tbody></table></div><div class="admin-tools"><button class="text-button danger" @click="clearSubmissions" :disabled="!submissions.length">Clear all submissions</button><span>Results are stored on this device</span></div></div><div class="answer-key"><h3>Answer key <span>✳</span></h3><p>Names entered here are used to calculate scores. Keep this list private from players.</p><div v-for="snowman in snowmen" :key="snowman.id" class="answer-row"><span>Snowman {{ String(snowmen.indexOf(snowman)+1).padStart(2,'0') }}</span><input v-model="snowman.answer" @change="saveSnowmen" placeholder="Add the employee's name"></div></div></section>
  </main><footer class="site-footer"><span>SNOWMATES <b>✳</b> MADE FOR THE HOLIDAY SEASON</span><span>GO ON, <strong>GIVE IT A GUESS.</strong></span></footer><div v-if="toast" class="toast">{{ toast }}</div>
</div>
</template>
<script>
import { gsap } from 'gsap';
import appOptions from '../app.js';

export default {
  ...appOptions,
  computed: {
    ...appOptions.computed,
    hasPlayedName() {
      const normalize = value => String(value || '').trim().replace(/\s+/g, ' ').toLocaleLowerCase();
      const name = normalize(this.playerName);
      return !!name && this.submissions.some(submission => normalize(submission.name) === name);
    },
  },
  mounted() {
    this.animateScreen();
  },
  watch: {
    view() { this.$nextTick(() => this.animateScreen()); },
    currentIndex() {
      this.$nextTick(() => gsap.fromTo('.puzzle-image img',
        { scale: 1.07, autoAlpha: 0.65 },
        { scale: 1, autoAlpha: 1, duration: 0.48, ease: 'power2.out' }));
    },
  },
  methods: {
    ...appOptions.methods,
    animateScreen() {
      const targets = {
        home: '.intro h1, .intro-copy, .entry-card',
        game: '.progress-area, .puzzle-card',
        complete: '.complete-card',
        'admin-login': '.admin-card',
        admin: '.admin-head, .stat-card, .results-card, .answer-key',
      }[this.view];
      if (targets) gsap.fromTo(targets, { y: 16, autoAlpha: 0 },
        { y: 0, autoAlpha: 1, stagger: 0.07, duration: 0.48, ease: 'power3.out', clearProps: 'transform' });
    },
    startGame() {
      if (this.hasPlayedName) return;
      appOptions.methods.startGame.call(this);
    },
  },
};
</script>
