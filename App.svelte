<script>
    import { run } from 'svelte/legacy';

    import { onMount, onDestroy } from 'svelte';

    let receiptData = $state({
        companyName: "example store",
        addressStreet: "123 totallyreal Street",
        addressCityZip: "superreal city, A1B 2C3",
        telephone: "(438) 308-8233",
        cashierId: "1",
        managerName: "Jane Doe",
        items: [
            { name: "real item (wink wink)", qty: 1, price: 9.99 },
        ],
        subTotal: 0,
        total: 0,
        paymentMethod: "VISA",
        barcodeNumber: "", 
    });

    let outputArea = $state();
    let averageCharWidth = 8;
    let viewWidthChars = 0;

    function generateBarcodeString() {
        const dataString = 
            `CN:${receiptData.companyName}|` +
            `ADDR:${receiptData.addressStreet}, ${receiptData.addressCityZip}|` +
            `TEL:${receiptData.telephone}|` +
            `CASHIER:${receiptData.cashierId}|` +
            `MANAGER:${receiptData.managerName}|` +
            `ITEMS:${receiptData.items.map(item => `${item.name}x${item.qty}@${item.price.toFixed(2)}`).join(',')}|` +
            `SUBTOTAL:$${receiptData.subTotal.toFixed(2)}|` +
            `TOTAL:$${receiptData.total.toFixed(2)}|` +
            `PM:${receiptData.paymentMethod}`;
        
        receiptData.barcodeNumber = dataString;
    }



    function getAverageCharWidth() {
        if (!outputArea) return;
        const tempSpan = document.createElement('span');
        tempSpan.style.visibility = 'hidden';
        tempSpan.style.fontFamily = 'monospace';
        tempSpan.textContent = ' ';
        document.body.appendChild(tempSpan);
        const width = tempSpan.offsetWidth;
        document.body.removeChild(tempSpan);
        averageCharWidth = width || 8;
        updateViewWidth();
    }

    function updateViewWidth() {
        if (outputArea && averageCharWidth > 0) {
            viewWidthChars = Math.floor(outputArea.offsetWidth / averageCharWidth) - 4;
            generateReceiptString();
        }
    }

    function createSpacer(char = ':') {
        const width = Math.max(20, viewWidthChars);
        return '\n' + char.repeat(width) + '\n';
    }

    function centerText(text) {
        const padding = Math.max(0, viewWidthChars - text.length);
        const paddingLeft = Math.floor(padding / 2);
        return ' '.repeat(paddingLeft) + text + ' '.repeat(padding - paddingLeft);
    }

    function alignLeftRight(leftText, rightText) {
        const totalLength = leftText.length + rightText.length;
        const padding = Math.max(1, viewWidthChars - totalLength);
        return leftText + ' '.repeat(padding) + rightText;
    }

    let receiptContent = $state("");

    function generateReceiptString() {
        const wsspacer = '\n\n';
        const mainSpacer = createSpacer(':');
        const thinSpacer = createSpacer('-');
        let output = '';
        output += centerText(receiptData.companyName) + '\n';
        output += centerText(receiptData.addressStreet) + '\n';
        output += centerText(receiptData.addressCityZip) + '\n';
        output += centerText("Tel: " + receiptData.telephone) + '\n';
        output += mainSpacer + wsspacer;
        output += `Cashier: #${receiptData.cashierId}\n`;
        output += `Manager: ${receiptData.managerName}\n`;
        output += mainSpacer + wsspacer;
        output += alignLeftRight('Name Qty', 'Price') + '\n';
        output += wsspacer;
        receiptData.items.forEach(item => {
            const priceFormatted = `$${item.price.toFixed(2)}`;
            output += alignLeftRight(`${item.name} x ${item.qty}`, priceFormatted) + '\n';
        });
        output += wsspacer + mainSpacer + wsspacer;
        output += alignLeftRight('Sub Total', `$${receiptData.subTotal.toFixed(2)}`) + '\n';
        output += alignLeftRight('TOTAL (incl. GST & QST)', `$${((receiptData.total*0.14975)+receiptData.total).toFixed(2)}`) + '\n';
        output += `Payment Method(s): ${receiptData.paymentMethod}\n`;
        output += thinSpacer;
        output += centerText("THANKS FOR YOUR BUSINESS!") + '\n';
        receiptContent = output;
    }

    function handleResize() {
        getAverageCharWidth();
    }

    onMount(() => {
				generateBarcodeString();
        getAverageCharWidth();
        window.addEventListener('resize', handleResize);
    });

    onDestroy(() => {
        window.removeEventListener('resize', handleResize);
    });

    function addItem() {
        receiptData.items = [...receiptData.items, { name: "", qty: 1, price: 0.00 }];
    }

    function removeItem(index) {
        receiptData.items = receiptData.items.slice(0, index).concat(receiptData.items.slice(index + 1));
    }
    let barcodeImageUrl = $derived((() => {
        const apiBaseUrl = "https://barcodeapi.org/api";
        const format1 = "dm";
				const format2 = "qr";
        const encodedData = encodeURIComponent(receiptData.barcodeNumber);
        return [`${apiBaseUrl}/${format1}/${encodedData}`,`${apiBaseUrl}/${format2}/${encodedData}`];
    })());
    run(() => {
        const newSubTotal = receiptData.items.reduce((sum, item) => sum + item.qty * item.price, 0);
        receiptData.subTotal = newSubTotal;
        receiptData.total = newSubTotal;
        generateReceiptString();
        generateBarcodeString();
    });
</script>
<style>
	    textarea {
        width: 90%;
        height: 600px;
        margin: 20px;
        font-family: monospace;
        white-space: pre;
        overflow: auto;
        box-sizing: border-box;
        padding: 10px;
        min-width: 300px;
    }
    .barcode-container {
        text-align: center;
        margin: 20px;
    }
    .barcode-container img {
        display: block;
        margin: 0 auto;
    }
    .controls {
        margin: 20px;
        padding: 10px;
        border: 1px solid #ccc;
    }
    .control-group {
        margin-bottom: 10px;
    }
    .control-group label {
        display: block;
        margin-bottom: 5px;
        font-weight: bold;
    }
    .control-group input {
        width: 100%;
        padding: 5px;
        box-sizing: border-box;
    }
    .item-controls {
        display: flex;
        gap: 10px;
        align-items: center;
        margin-bottom: 5px;
        flex-wrap: nowrap;
    }
    .item-controls input {
        padding: 5px;
        box-sizing: border-box;
        min-width: 0;
    }
    .item-controls input:first-child {
        flex-basis: 50%;
    }
    .item-controls input:nth-child(2), .item-controls input:nth-child(3) {
        flex-basis: 25%;
    }
    .remove-btn {
        background-color: #ff4d4d;
        color: white;
        border: none;
        padding: 5px 10px;
        cursor: pointer;
        border-radius: 4px;
        white-space: nowrap;
    }
    .add-item-btn {
        margin-top: 10px;
        padding: 8px;
        width: 100%;
        background-color: #4CAF50;
        color: white;
        border: none;
        cursor: pointer;
        border-radius: 4px;
    }
</style>
<div class="controls">
    <h3>Edit Receipt Data</h3>
    <div class="control-group">
        <label for="companyName">Company Name:</label>
        <input id="companyName" type="text" bind:value={receiptData.companyName} oninput={generateReceiptString} />
    </div>
    <div class="control-group">
        <label for="streetAddress">Street Address:</label>
        <input id="streetAddress" type="text" bind:value={receiptData.addressStreet} oninput={generateReceiptString} />
    </div>
    <div class="control-group">
        <label for="cityAddress">City & ZIP code:</label>
        <input id="cityAddress" type="text" bind:value={receiptData.addressCityZip} oninput={generateReceiptString} />
    </div>
    <div class="control-group">
        <label for="phone">Phone Number:</label>
        <input id="phone" type="text" bind:value={receiptData.telephone} oninput={generateReceiptString} />
    </div>
    <div class="control-group">
        <label for="cashierId">Cashier ID:</label>
        <input id="cashierId" type="text" bind:value={receiptData.cashierId} oninput={generateReceiptString} />
    </div>
    <div class="control-group">
        <label for="managerName">Manager Name:</label>
        <input id="managerName" type="text" bind:value={receiptData.managerName} oninput={generateReceiptString} />
    </div>
    <h4>Items List</h4>
    {#each receiptData.items as item, index}
        <div class="item-controls">
            <input type="text" bind:value={item.name} oninput={generateReceiptString} placeholder="Item Name"/>
            <input type="number" bind:value={item.qty} oninput={generateReceiptString} min="1"/>
            <input type="number" bind:value={item.price} oninput={generateReceiptString} min="0" step="0.01"/>
            <button class="remove-btn" onclick={() => removeItem(index)}>Remove</button>
        </div>
    {/each}
    <button class="add-item-btn" onclick={addItem}>Add Item</button>
</div>

<textarea bind:this={outputArea} value={receiptContent} readonly></textarea>

<div class="barcode-container">
    {#if receiptData.barcodeNumber}
        <img src={barcodeImageUrl[0]} alt="Data Matrix Barcode"/>
				<br>
				<img src={barcodeImageUrl[1]} alt="Data Matrix Barcode"/>
    {:else}
        <p>Barcode will appear here once data is entered.</p>
    {/if}
</div>
