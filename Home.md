`var selectCard = document.querySelectorAll('[data-select-card]');`

`selectCard.forEach(function (currentCard) {`
    `currentCard.addEventListener('click', function (e) {`
        `var card = this;`
        `var input = getInput(card);`
        `selectInput(input);`
    `})`
`});`

`var getInput = function (element) {`
    `var siblings = getSiblings(element);`
    `var input;`

    `siblings.forEach(function (e) {`
        `if ((e.nodeName == 'INPUT') && (e.type == 'radio' || e.type == 'checkbox')) {`
            `input = e;`

        `}`
    `})`

    `return input;`
`}`

`var getSiblings = function (element) {`
    `var siblings = [];`
    `var sibling = element.parentNode.firstChild;`
    `for (; sibling; sibling = sibling.nextSibling) {`
        `if (sibling.nodeType !== 1 || sibling === element) continue;`
        `siblings.push(sibling);`
    `}`
    `return siblings;`
`};`

`var selectInput = function (x) {`
    `x.checked = true;`
`};`