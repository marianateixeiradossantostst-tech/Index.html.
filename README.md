let state = {
    score: 0,
    clickValue: 1,
    autoValue: 0,
    costs: { auto: 10, multi: 50 },
    missions: [
        { id: 1, text: "Chegue a 100 pontos", goal: 100, reward: 50, done: false },
        { id: 2, text: "Compre 5 Auto-Clickers", goal: 5, type: 'auto', reward: 200, done: false }
    ]
};

const scoreEl = document.getElementById('score');
const btn = document.getElementById('main-button');

// Função de Clique
btn.addEventListener('click', () => {
    state.score += state.clickValue;
    update();
});

// Comprar Upgrades
function buy(type) {
    if (type === 'auto' && state.score >= state.costs.auto) {
        state.score -= state.costs.auto;
        state.autoValue += 1;
        state.costs.auto = Math.floor(state.costs.auto * 1.5);
    } else if (type === 'multi' && state.score >= state.costs.multi) {
        state.score -= state.costs.multi;
        state.clickValue *= 2;
        state.costs.multi = Math.floor(state.costs.multi * 3);
    }
    update();
}

// Mudar Skin
function setSkin(color, icon) {
    if (state.score >= 100 || color === '#3498db') {
        document.documentElement.style.setProperty('--cor-btn', color);
        btn.innerText = icon;
    } else {
        alert("Pontos insuficientes para esta skin!");
    }
}

// Sistema de Missões
function checkMissions() {
    const list = document.getElementById('mission-list');
    list.innerHTML = "";
    
    state.missions.forEach(m => {
        if (!m.done) {
            let isComplete = false;
            if (!m.type && state.score >= m.goal) isComplete = true;
            if (m.type === 'auto' && state.autoValue >= m.goal) isComplete = true;

            if (isComplete) {
                state.score += m.reward;
                m.done = true;
                alert("Missão Concluída: " + m.text + " | Bônus: " + m.reward);
            } else {
                list.innerHTML += `<div class="mission">${m.text}</div>`;
            }
        }
    });
}

// Loop e Atualização
function update() {
    scoreEl.innerText = Math.floor(state.score);
    document.getElementById('rank-score').innerText = Math.floor(state.score);
    document.getElementById('c-auto').innerText = state.costs.auto;
    document.getElementById('c-multi').innerText = state.costs.multi;
    document.getElementById('multi-val').innerText = state.clickValue;
    document.getElementById('auto-val').innerText = state.autoValue;
    checkMissions();
}

setInterval(() => {
    if (state.autoValue > 0) {
        state.score += state.autoValue / 10; // Roda a cada 100ms
        update();
    }
}, 100);
let state = {
    score: 0,
    clickValue: 1,
    autoValue: 0,
    costs: { auto: 10, multi: 50 },
    missions: [
        { id: 1, text: "Chegue a 100 pontos", goal: 100, reward: 50, done: false },
        { id: 2, text: "Compre 5 Auto-Clickers", goal: 5, type: 'auto', reward: 200, done: false }
    ]
};

const scoreEl = document.getElementById('score');
const btn = document.getElementById('main-button');

// Função de Clique
btn.addEventListener('click', () => {
    state.score += state.clickValue;
    update();
});

// Comprar Upgrades
function buy(type) {
    if (type === 'auto' && state.score >= state.costs.auto) {
        state.score -= state.costs.auto;
        state.autoValue += 1;
        state.costs.auto = Math.floor(state.costs.auto * 1.5);
    } else if (type === 'multi' && state.score >= state.costs.multi) {
        state.score -= state.costs.multi;
        state.clickValue *= 2;
        state.costs.multi = Math.floor(state.costs.multi * 3);
    }
    update();
}

// Mudar Skin
function setSkin(color, icon) {
    if (state.score >= 100 || color === '#3498db') {
        document.documentElement.style.setProperty('--cor-btn', color);
        btn.innerText = icon;
    } else {
        alert("Pontos insuficientes para esta skin!");
    }
}

// Sistema de Missões
function checkMissions() {
    const list = document.getElementById('mission-list');
    list.innerHTML = "";
    
    state.missions.forEach(m => {
        if (!m.done) {
            let isComplete = false;
            if (!m.type && state.score >= m.goal) isComplete = true;
            if (m.type === 'auto' && state.autoValue >= m.goal) isComplete = true;

            if (isComplete) {
                state.score += m.reward;
                m.done = true;
                alert("Missão Concluída: " + m.text + " | Bônus: " + m.reward);
            } else {
                list.innerHTML += `<div class="mission">${m.text}</div>`;
            }
        }
    });
}

// Loop e Atualização
function update() {
    scoreEl.innerText = Math.floor(state.score);
    document.getElementById('rank-score').innerText = Math.floor(state.score);
    document.getElementById('c-auto').innerText = state.costs.auto;
    document.getElementById('c-multi').innerText = state.costs.multi;
    document.getElementById('multi-val').innerText = state.clickValue;
    document.getElementById('auto-val').innerText = state.autoValue;
    checkMissions();
}

setInterval(() => {
    if (state.autoValue > 0) {
        state.score += state.autoValue / 10; // Roda a cada 100ms
        update();
    }
}, 100);
