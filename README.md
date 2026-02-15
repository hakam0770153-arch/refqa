function surprise() {
    const card = document.querySelector('.card');
    card.innerHTML = `
        <h1 style="font-size: 3rem;">💍</h1>
        <h2 style="color: #ff2e63;">رفقه... تقبلين تبقين وياي طول العمر؟</h2>
        <div style="display: flex; gap: 20px; justify-content: center; margin-top: 20px;">
            <button onclick="celebrate()" style="background: #28a745;">أكيد نعم! ❤️</button>
            <button onclick="celebrate()" style="background: #ff2e63;">نعمين مو بس وحدة! 😍</button>
        </div>
    `;
}

function celebrate() {
    alert("أجمل 'نعم' في حياتي! 💍❤️");
    // هنا يمكن إضافة تأثير الألعاب النارية (Confetti)
}
