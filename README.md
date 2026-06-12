# Kutubxona-Tizimi-
const pizzaData = [

    {
        id: 1,
        category: 1,
        name: "Маргарита",
        desc: "Томатный соус, сыр моцарелла и свежий базилик",
        price: 180,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/4.png"
    },
    {
        id: 2,
        category: 1,
        name: "Пепперони",
        desc: "Пикантная пепперони, моцарелла и фирменный томатный соус",
        price: 220,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/12.png"
    },
    {
        id: 3,
        category: 2,
        name: "Четыре сыра",
        desc: "Классическое сочетание моцареллы, пармезана, чеддера и дор-блю",
        price: 250,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/13.png"
    },
    {
        id: 4,
        category: 3,
        name: "Вегетарианская",
        desc: "Болгарский перец, грибы, маслины, томаты и моцарелла",
        price: 190,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/14.png"
    },
    {
        id: 5,
        category: 4,
        name: "Цыпленок барбекю",
        desc: "Курица гриль, соус барбекю, красный лук и моцарелла",
        price: 240,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/28.png"
    },
    {
        id: 6,
        category: 1,
        name: "Гавайская",
        desc: "Куриное филе, кусочки сладкого ананаса и сыр моцарелла",
        price: 210,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/7.png"
    },
    {
        id: 7,
        category: 1,
        name: "Мясной микс",
        desc: "Говядина, пепперони, индейка и ароматные копченые колбаски",
        price: 280,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/15.png"
    },
    {
        id: 8,
        category: 5,
        name: "Диабло",
        desc: "Острый перец халапеньо, говядина и фирменный острый соус",
        price: 260,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/17.png"
    },
    {
        id: 9,
        category: 3,
        name: "Грибная",
        desc: "Свежие шампиньоны, моцарелла и нежный сливочный соус",
        price: 170,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/22.png"
    },
    {
        id: 10,
        category: 1,
        name: "Морская",
        desc: "Креветки, кальмары, маслины и сыр моцарелла",
        price: 320,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/26.png"
    },
    {
        id: 11,
        category: 2,
        name: "Сырный цыпленок",
        desc: "Куриное филе, увеличенная порция сыра и сливочный соус",
        price: 230,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/32.png"
    },
    {
        id: 12,
        category: 1,
        name: "Охотничья",
        desc: "Копченые колбаски, маринованные огурчики, лук и моцарелла",
        price: 245,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/6.png"
    },
    {
        id: 13,
        category: 1,
        name: "Цыпленок карри",
        desc: "Куриное филе, соус карри, сладкая кукуруза и моцарелла",
        price: 235,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/8.png"
    },
    {
        id: 14,
        category: 3,
        name: "Греческая",
        desc: "Сыр фетаки, томаты, свежие огурцы, маслины и оливковое масло",
        price: 200,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/9.png"
    },
    {
        id: 15,
        category: 1,
        name: "Азиатская",
        desc: "Курица, кунжут, сладкий перец и оригинальный соус терияки",
        price: 255,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/11.png"
    },
    {
        id: 16,
        category: 6,
        name: "Фирменная",
        desc: "Эксклюзивный рецепт от шеф-повара со всеми ингредиентами",
        price: 350,
        img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/16.png"
    },


    {
        id: 17, category: 1, name: "Мясная",
        desc: "Цыпленок, ветчина, пикантная пепперони, острая чоризо, моцарелла, фирменный томатный соус",
        price: 250, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/24.png"
    },
    {
        id: 18, category: 1, name: "Цыпленок ранч",
        desc: "Цыпленок, ветчина, соус ранч, моцарелла, томаты, чеснок",
        price: 250, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/27.png"
    },
    {
        id: 19, category: 4, name: "Колбаски барбекю",
        desc: "Острая чоризо, соус барбекю, томаты, красный лук, моцарелла, фирменный томатный соус",
        price: 200, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/30.png"
    },
    {
        id: 20, category: 6, name: "Пицца из половинок",
        desc: "Соберите свою пиццу 35 см с двумя разными вкусами",
        price: 360, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/2.png"
    },
    {
        id: 21, category: 2, name: "Сырная ",
        desc: "Моцарелла, сыры чеддер и пармезан, фирменный соус альфредо",
        price: 160, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/3.png"
    },
    {
        id: 22, category: 1, name: "Пепперони фреш",
        desc: "Пикантная пепперони, увеличенная порция моцареллы, томаты, фирменный томатный соус",
        price: 150, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/5.png"
    },
    {
        id: 23, category: 1, name: "Домашняя",
        desc: "Пикантная пепперони, ветчина, маринованные огурчики, томаты, моцарелла, фирменный томатный соус",
        price: 220, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/18.png"
    },
    {
        id: 24, category: 4, name: "Чизбургер-пицца",
        desc: "Мясной соус болоньезе, соус бургер, маринованные огурчики, томаты, красный лук, моцарелла",
        price: 230, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/23.png"
    },
    {
        id: 25, category: 2, name: "Четыре сыра ",
        desc: "Сыр блю чиз, смесь сыров чеддер и пармезан, моцарелла, фирменный соус альфредо",
        price: 230, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/25.png"
    },
    {
        id: 26, category: 1, name: "Пепперони",
        desc: "Пикантная пепперони, увеличенная порция моцареллы, фирменный томатный соус",
        price: 200, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/21.png"
    },
    {
        id: 27, category: 4, name: "Цыпленок карри",
        desc: "Цыпленок, ананасы, соус карри, красный лук, сладкий перец, моцарелла, фирменный томатный соус",
        price: 240, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/1.png"
    },
    {
        id: 28, category: 1, name: "Гавайская",
        desc: "Ветчина, ананасы, моцарелла, фирменный томатный соус",
        price: 210, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/29.png"
    },
    {
        id: 29, category: 3, name: "Овощи гриль",
        desc: "Овощи гриль, томаты, красный лук, моцарелла, соус песто, фирменный томатный соус, чеснок",
        price: 250, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/31.png"
    },
    {
        id: 30, category: 6, name: "Пицца-конструктор",
        desc: "В основе увеличенная порция моцареллы и фирменный томатный соус, а другие ингредиенты можно выбрать",
        price: 160, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/10.png"
    },
    {
        id: 31, category: 3, name: "Маргарита 🌱",
        desc: "Увеличенная порция моцареллы, томаты, итальянские травы, фирменный томатный соус",
        price: 180, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/20.png"
    },
    {
        id: 32, category: 3, name: "Ветчина и грибы",
        desc: "Ветчина, шампиньоны, увеличенная порция моцареллы, фирменный томатный соус",
        price: 190, img: "https://react-pizza-v2-psi.vercel.app/assets/img/products/19.png"
    }
];

for (let i = 0; i <= 1; i++) {
    console.log(i + " salom");
}
// Bu kod 10 marta "salom" chiqarib beradi.

const sortBlock = document.querySelector('.sort');
const sortPopup = document.getElementById('sort-popup');
const sortSelected = document.getElementById('sort-selected');
const sortItems = document.querySelectorAll('.sort-popup li');


sortBlock.addEventListener('click', (e) => {
    sortBlock.classList.toggle('active');
    sortPopup.style.display = sortBlock.classList.contains('active') ? 'block' : 'none';
    e.stopPropagation();
});

sortItems.forEach(item => {
    item.addEventListener('click', () => {
        sortItems.forEach(li => li.classList.remove('active'));
        item.classList.add('active');
        sortSelected.innerText = item.innerText;

        const type = item.innerText;
        sortPizzas(type);
    });
});

document.addEventListener('click', () => {
    sortBlock.classList.remove('active');
    sortPopup.style.display = 'none';
});

function sortPizzas(type) {
    if (type === 'цене') {
        pizzaData.sort((a, b) => a.price - b.price);
    } else if (type === 'популярности') {
        pizzaData.sort((a, b) => b.category - a.category);
    } else if (type === 'алфавиту') {
        pizzaData.sort((a, b) => a.name.localeCompare(b.name));
    }
    renderPizzas();
}

let cart = [];
let currentCategory = "Все";
let searchQuery = "";
let currentPage = 1;
const itemsPerPage = 16;

function renderPizzas() {
    const pizzaList = document.getElementById('pizza-list');

    const cats = ["Все", "Мясные", "Сырные", "Вегетарианские", "Гриль", "Острые", "Закрытые"];

    let filteredData = pizzaData.filter(pizza => {
        const matchCategory = currentCategory === "Все" || cats[pizza.category] === currentCategory;
        const matchSearch = pizza.name.toLowerCase().includes(searchQuery.toLowerCase());
        return matchCategory && matchSearch;
    });

    const startIndex = (currentPage - 1) * itemsPerPage;
    const paginatedData = filteredData.slice(startIndex, startIndex + itemsPerPage);

    if (paginatedData.length === 0) {
        pizzaList.innerHTML = `<h2 style="grid-column: 1/5; text-align: center; width: 100%; padding: 50px;">Ничего не найдено 😕</h2>`;
        updatePaginationUI(0);
        return;
    }

    pizzaList.innerHTML = paginatedData.map(pizza => {
        const cartItem = cart.find(item => item.id === pizza.id);
        const count = cartItem ? cartItem.count : 0;

        return `
<div class="pizza-card" style="animation: fadeIn 0.5s ease forwards">
    <img src="${pizza.img}" alt="${pizza.name}">
    <h4>${pizza.name}</h4>
    <p class="description">${pizza.desc}</p>
    <div class="selector">
        <ul>
            <li class="active" onclick="selectOption(this)">традиционное</li>
            <li onclick="selectOption(this)">тонкое</li>
        </ul>
        <ul>
            <li class="active" onclick="selectOption(this)">25 см</li>
            <li onclick="selectOption(this)">30 см</li>
            <li onclick="selectOption(this)">35 см</li>
        </ul>
    </div>
    <div class="card-bottom">
        <div class="price">от ${pizza.price} ₽</div>
        <button class="add-btn ${count > 0 ? 'added' : ''}" onclick="addToCart(${pizza.id})">
            <b>+</b> В корзину ${count > 0 ? `<span>${count}</span>` : ''}
        </button>
    </div>
</div>`;
    }).join('');

    updatePaginationUI(filteredData.length);
}

function updatePaginationUI(totalItems) {
    const totalPages = Math.ceil(totalItems / itemsPerPage);
    const pagesContainer = document.querySelector('.gg');
    pagesContainer.innerHTML = '';

    const pageToDisplay = [1, 2];

    pageToDisplay.forEach(i => {
        if (i > totalPages && totalPages > 0) return;

        const btn = document.createElement('div');
        btn.innerText = i;
        if (i === currentPage) btn.classList.add('active-page');

        btn.onclick = () => {
            currentPage = i;
            renderPizzas();
            window.scrollTo({top: 400, behavior: 'smooth'});
        };
        pagesContainer.appendChild(btn);
    });
}

function addToCart(id) {
    const pizza = pizzaData.find(p => p.id === id);
    const inCart = cart.find(item => item.id === id);

    if (inCart) {
        inCart.count++;
    } else {
        cart.push({...pizza, count: 1});
    }

    updateUI();
}

function updateUI() {
    const totalQty = cart.reduce((sum, item) => sum + item.count, 0);
    const totalPrice = cart.reduce((sum, item) => sum + (item.price * item.count), 0);

    document.getElementById('h-cart-count').innerText = totalQty;
    document.getElementById('h-total-price').innerText = totalPrice + " ₽";

    renderPizzas();
    renderCartItems();
}

function renderCartItems() {
    const emptyDiv = document.getElementById('empty-cart');
    const fullDiv = document.getElementById('full-cart');
    const container = document.getElementById('cart-items-container');
    const checkList = document.getElementById('check-items-list');

    if (cart.length === 0) {
        emptyDiv.style.display = 'block';
        fullDiv.style.display = 'none';
        return;
    }
    emptyDiv.style.display = 'none';
    fullDiv.style.display = 'block';

    container.innerHTML = cart.map(item => `
        <div class="cart-item-row">
            <div style="display:flex; align-items:center; gap:15px; flex:1">
                <img src="${item.img}" width="60">
                <div>
                    <h4 style="color:#000; margin:0">${item.name}</h4>
                    <p style="margin:0; font-size:12px; color:#888">25 см, традиционное</p>
                    <div style="display:flex; align-items:center; gap:10px; margin-top:5px">
                        <button class="q-btn" onclick="changeQty(${item.id}, -1)">-</button>
                        <b>${item.count}</b>
                        <button class="q-btn" onclick="changeQty(${item.id}, 1)">+</button>
                    </div>
                </div>
            </div>
            <b style="font-size:18px">${item.price * item.count} ₽</b>
            <button class="remove-btn" onclick="removeItem(${item.id})" style="margin-left:15px">×</button>
        </div>
    `).join('');

    let total = 0;
    checkList.innerHTML = cart.map(item => {
        const itemSum = item.price * item.count;
        total += itemSum;
        return `<tr><td style="padding:5px 0">${item.name}</td><td align="center">${item.count}</td><td align="right">${itemSum}</td></tr>`;
    }).join('');

    document.getElementById('check-total-price').innerText = total + " ₽";
}

function changeQty(id, delta) {
    const item = cart.find(i => i.id === id);
    if (item) {
        item.count += delta;
        if (item.count <= 0) removeItem(id);
    }
    updateUI();
}

function removeItem(id) {
    cart = cart.filter(i => i.id !== id);
    updateUI();
}

function clearCart() {
    cart = [];
    updateUI();
}


function showCart() {
    document.getElementById('main-page').style.display = 'none';
    document.getElementById('cart-page').style.display = 'block';
    window.scrollTo(0, 0);
    renderCartItems();
}

function showMain() {
    document.getElementById('main-page').style.display = 'block';
    document.getElementById('cart-page').style.display = 'none';
}

document.getElementById('searchInput').addEventListener('input', (e) => {
    searchQuery = e.target.value;
    currentPage = 1;
    renderPizzas();
});

document.querySelectorAll('.categories li').forEach(item => {
    item.addEventListener('click', () => {
        document.querySelectorAll('.categories li').forEach(li => li.classList.remove('active'));
        item.classList.add('active');
        currentCategory = item.innerText.trim();
        currentPage = 1;
        renderPizzas();
    });
});

function selectOption(element) {
    const siblings = element.parentNode.querySelectorAll('li');
    siblings.forEach(li => li.classList.remove('active'));

    element.classList.add('active');
}

renderPizzas();
