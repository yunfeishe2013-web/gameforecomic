let gameState = {
    currentCase: null,
    currentAct: 0,
    currentDialog: 0,
    evidenceBag: [],
    score: 0
};

// 启动游戏
function startGame(difficulty) {
    document.getElementById('start-screen').style.display = 'none';
    document.getElementById('main-game').style.display = 'block';
    
    // 简单逻辑：初级选简单案例，高级选复杂案例
    const caseKey = difficulty === 'junior' ? 'contract_basic' : 'ip_complex';
    loadCase(caseKey);
}

// 加载案件
function loadCase(caseId) {
    gameState.currentCase = 剧本数据[caseId];
    gameState.currentAct = 0;
    gameState.currentDialog = 0;
    gameState.evidenceBag = [];
    
    updateCaseUI();
    showNextScene();
}

// 更新UI
function updateCaseUI() {
    const c = gameState.currentCase;
    if (!c) return;
    
    document.getElementById('case-title').textContent = c.title;
    document.getElementById('case-type').textContent = c.type;
    document.getElementById('case-stage').textContent = `第${gameState.currentAct + 1}幕`;
    document.getElementById('evidence-count').textContent = gameState.evidenceBag.length;
    
    // 更新证据列表
    const list = document.getElementById('evidence-list');
    list.innerHTML = '';
    gameState.evidenceBag.forEach(item => {
        const li = document.createElement('li');
        li.textContent = item;
        list.appendChild(li);
    });
    
    document.getElementById('law-btn').disabled = false;
}

// 显示下一幕
function showNextScene() {
    const c = gameState.currentCase;
    if (!c) return;

    const act = c.scenes[gameState.currentAct];
    if (!act) {
        endGame(true); // 通关
        return;
    }

    document.getElementById('case-stage').textContent = act.title;
    displayDialog(act.dialog.text);
    document.getElementById('speaker').textContent = act.dialog.name;

    // 自动收集该幕的线索
    if (act.evidence) {
        act.evidence.forEach(e => {
            if (!gameState.evidenceBag.includes(e)) {
                gameState.evidenceBag.push(e);
            }
        });
        updateCaseUI();
    }
}

// 下一句对话
function nextDialog() {
    const c = gameState.currentCase;
    const act = c.scenes[gameState.currentAct];
    
    gameState.currentDialog++;
    
    if (gameState.currentDialog >= act.dialog.length) {
        // 本幕结束，进入下一幕
        gameState.currentAct++;
        gameState.currentDialog = 0;
        showNextScene();
    } else {
        const line = act.dialog[gameState.currentDialog];
        displayDialog(line.text);
        document.getElementById('speaker').textContent = line.name;
    }
}

// 显示对话
function displayDialog(text) {
    document.getElementById('dialog-text').textContent = text;
}

// 查阅法条 (教学辅助)
function showLegalGuide() {
    const act = gameState.currentCase.scenes[gameState.currentAct];
    alert(`【法律指引】\n${act.law_hint}`);
}

// 结束游戏
function endGame(success) {
    document.getElementById('main-game').style.display = 'none';
    document.getElementById('end-screen').style.display = 'block';
    
    const title = document.getElementById('end-title');
    const result = document.getElementById('end-result');
    
    if (success) {
        title.textContent = " 案件胜诉！";
        result.textContent = `您成功运用法律知识解决了【${gameState.currentCase.title}】。您的判决逻辑严谨，证据链完整。`;
    } else {
        title.textContent = "️ 案件败诉";
        result.textContent = `在【${gameState.currentCase.title}】中，由于证据不足或法律适用错误，您未能达成预期目标。请重新审视案情。`;
    }
}

// 重新开始
function restartGame() {
    document.getElementById('end-screen').style.display = 'none';
    document.getElementById('start-screen').style.display = 'block';
}

// 键盘控制
document.addEventListener('keydown', function(e) {
    if (e.code === 'Space') {
        e.preventDefault();
        if (document.getElementById('main-game').style.display === 'block') {
            nextDialog();
        }
    }
});

// 初始化
function init() {
    console.log("法律剧本杀游戏已启动");
}
window.onload = init;