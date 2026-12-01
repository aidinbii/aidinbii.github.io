+++
title = "Randomizer (general)"
author = ["Aidin Biibosunov"]
lastmod = 2026-12-01T16:40:00+01:00
tags = ["teaching", "tools"]
categories = ["teaching"]
draft = false
type = "teaching"
hidden = true
+++

<textarea id="studentsInput" placeholder="Enter student names, one per line" rows="10" cols="50"></textarea><br><br>
<input type="number" id="numberInput" placeholder="Enter the number of selections" min="1">
<button onclick="selectRandomStudent()">Select Random Student</button>
<button onclick="resetSelection()">Reset Selection</button>
<div id="saveStatus" style="margin-top: 8px;"></div>

<div id="latestOutput" style="margin-top: 20px; font-weight: bold;"></div>
<div id="selectedStudentsOutput" style="margin-top: 10px; font-weight: bold;"></div>

<script>
const STORAGE_KEY = 'randomizer-general-state';
let selectedStudents = [];
let availableStudents = [];

function escapeHtml(text) {
    return String(text)
        .replace(/&/g, '&amp;')
        .replace(/</g, '&lt;')
        .replace(/>/g, '&gt;');
}

function renderSelectedStudents() {
    const output = document.getElementById('selectedStudentsOutput');
    if (selectedStudents.length === 0) {
        output.innerHTML = '';
        return;
    }
    const N = parseInt(document.getElementById('numberInput').value, 10);
    const outputText = selectedStudents.map((student, index) => {
        const separator = (!isNaN(N) && N > 0 && (index + 1) % N === 0) ? '<br>' : ', ';
        return escapeHtml(student) + separator;
    }).join('');
    output.innerHTML = 'Selected students:<br>' + outputText;
}

function saveState() {
    const studentsInput = document.getElementById('studentsInput').value;
    const numberInput = document.getElementById('numberInput').value;
    const status = document.getElementById('saveStatus');
    const hasContent = studentsInput.trim().length > 0 || numberInput !== '' || selectedStudents.length > 0;
    try {
        if (!hasContent) {
            localStorage.removeItem(STORAGE_KEY);
            status.innerText = '';
            return;
        }
        localStorage.setItem(STORAGE_KEY, JSON.stringify({
            studentsInput,
            numberInput,
            selectedStudents,
            availableStudents
        }));
        status.innerText = 'Saved in this browser. Open this page again on this device to continue.';
    } catch (e) {
        status.innerText = 'Could not save in this browser.';
    }
}

function loadState() {
    let raw;
    try {
        raw = localStorage.getItem(STORAGE_KEY);
    } catch (e) {
        return;
    }
    if (!raw) return;

    let state;
    try {
        state = JSON.parse(raw);
    } catch (e) {
        return;
    }
    if (!state || typeof state !== 'object') return;

    if (typeof state.studentsInput === 'string') {
        document.getElementById('studentsInput').value = state.studentsInput;
    }
    if (typeof state.numberInput === 'string' || typeof state.numberInput === 'number') {
        document.getElementById('numberInput').value = state.numberInput;
    }
    if (Array.isArray(state.selectedStudents)) {
        selectedStudents = state.selectedStudents.filter(name => typeof name === 'string');
    }
    if (Array.isArray(state.availableStudents)) {
        availableStudents = state.availableStudents.filter(name => typeof name === 'string');
    }
    renderSelectedStudents();
    if (selectedStudents.length > 0 || (typeof state.studentsInput === 'string' && state.studentsInput.trim())) {
        document.getElementById('saveStatus').innerText = 'Restored the last session saved in this browser.';
    }
}

function getRandomStudent() {
    if (availableStudents.length === 0) {
        return null;
    }
    const randomIndex = Math.floor(Math.random() * availableStudents.length);
    return availableStudents.splice(randomIndex, 1)[0];
}

function selectRandomStudent() {
    const N = parseInt(document.getElementById('numberInput').value, 10);
    const studentsInput = document.getElementById('studentsInput').value.trim();

    if (!studentsInput) {
        document.getElementById('latestOutput').innerText = 'Please enter a list of students.';
        return;
    }

    if (isNaN(N) || N < 1) {
        document.getElementById('latestOutput').innerText = 'Please enter a valid number greater than 0.';
        return;
    }

    if (selectedStudents.length === 0) {
        availableStudents = studentsInput.split('\n').map(student => student.trim()).filter(student => student.length > 0);
        if (availableStudents.length === 0) {
            document.getElementById('latestOutput').innerText = 'Please enter at least one student name.';
            return;
        }
        selectedStudents = [];
    }

    let exhausted = false;
    for (let i = 0; i < N; i++) {
        const randomStudent = getRandomStudent();
        if (randomStudent !== null) {
            selectedStudents.push(randomStudent);
        } else {
            exhausted = true;
            break;
        }
    }

    document.getElementById('latestOutput').innerText = exhausted ? 'All students have been selected.' : '';
    renderSelectedStudents();
    saveState();
}

function resetSelection() {
    document.getElementById('latestOutput').innerText = 'Selection reset. You can start over.';
    selectedStudents = [];
    availableStudents = [];
    renderSelectedStudents();
    saveState();
}

document.getElementById('studentsInput').addEventListener('input', saveState);
document.getElementById('numberInput').addEventListener('input', saveState);
loadState();
</script>

-   [Recommendations](/html_files/recommendations.html)
