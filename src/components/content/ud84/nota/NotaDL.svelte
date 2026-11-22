<script lang="ts">
    import { numberFormatter } from "../../../../library/utils/useFormat";
    import type { Receipt } from "./types";

    // Dot matrix: the printer driver dithers grey and colour into faint broken
    // dots, so this mode draws every rule, border and glyph in solid black and
    // lays the nota out across an A4 sheet.
    let { receipt, dotMatrix = false }: { receipt: Receipt; dotMatrix?: boolean } = $props();
    const ruleClass = $derived(dotMatrix ? "rule" : "divider my-2");
    const lineClass = $derived(dotMatrix ? "border-black" : "border-base-300");
</script>

<div class="nota-dl" class:dot-matrix={dotMatrix}>
    {#if receipt.dibatalkan}
        <div class="void-banner">TRANSAKSI DIBATALKAN</div>
    {/if}
    {#if receipt.dikoreksi && !receipt.dibatalkan}
        <div class="void-banner">NOTA KOREKSI &mdash; {receipt.dikoreksi_pada}</div>
    {/if}

    <div class="flex items-start justify-between gap-3">
        <h2 class="text-xl font-extrabold text-black">UD84</h2>
        <span>WhatsApp Admin <b class="font-extrabold">0858-5500-9169</b></span>
    </div>

    <div class="mt-2 space-y-1">
        <div>Pelanggan: <b>{receipt.tuan}</b></div>
        <div>Alamat: <b>{receipt.alamat}</b></div>
        <div>Tanggal: <b>{receipt.tanggal}</b></div>
        <div>Poin Anda: <b>{receipt.point}</b></div>
    </div>

    <div class={ruleClass}></div>

    <table class="table table-sm w-full">
        <thead>
            <tr class="font-bold">
                <th class="text-center">Qty</th>
                <th>Satuan</th>
                <th>Nama Barang</th>
                <th class="text-right">Harga</th>
                <th class="text-right">Jumlah</th>
            </tr>
        </thead>
        <tbody>
            {#each receipt.data as item}
                <tr>
                    <td class="text-center">{item.QUANTITY}</td>
                    <td>{item.SATUAN ?? '-'}</td>
                    <td>{item.NAMA}</td>
                    <td class="text-right">{numberFormatter.format(item.HARGA)}</td>
                    <td class="text-right">{numberFormatter.format(item.JUMLAH)}</td>
                </tr>
            {:else}
                <tr>
                    <td colspan="5" class="text-center">Tidak ada rincian barang</td>
                </tr>
            {/each}
        </tbody>
    </table>

    <div class={ruleClass}></div>

    <div class="space-y-1">
        {#if receipt.ringkasan.POTONGAN > 0}
            <div class="flex justify-between gap-3">
                <span>Total Barang</span>
                <span>{numberFormatter.format(receipt.ringkasan.TOTAL_BARANG)}</span>
            </div>
            <div class="flex justify-between gap-3">
                <span>Potongan</span>
                <span>− {numberFormatter.format(receipt.ringkasan.POTONGAN)}</span>
            </div>
            <div class="flex justify-between gap-3 border-t {lineClass} pt-1 total">
                <span>Total Tagihan</span>
                <span>{numberFormatter.format(receipt.ringkasan.TOTAL_TAGIHAN)}</span>
            </div>
        {:else}
            <div class="flex justify-between gap-3 total">
                <span>Total</span>
                <span>{numberFormatter.format(receipt.ringkasan.TOTAL_TAGIHAN)}</span>
            </div>
        {/if}

        {#if receipt.ringkasan.CASH > 0}
            <div class="flex justify-between gap-3">
                <span>Pembayaran Cash</span>
                <span>{numberFormatter.format(receipt.ringkasan.CASH)}</span>
            </div>
        {/if}
        {#if receipt.ringkasan.DP > 0}
            <div class="flex justify-between gap-3">
                <span>Pembayaran DP</span>
                <span>{numberFormatter.format(receipt.ringkasan.DP)}</span>
            </div>
        {/if}
        {#if receipt.ringkasan.SISA > 0}
            <div class="flex justify-between gap-3 border-t {lineClass} pt-1 font-bold" class:text-error={!dotMatrix}>
                <span>Sisa Tagihan</span>
                <span>{numberFormatter.format(receipt.ringkasan.SISA)}</span>
            </div>
        {/if}
        {#if receipt.ringkasan.KEMBALIAN > 0}
            <div class="flex justify-between gap-3 border-t {lineClass} pt-1 font-bold">
                <span>Kembalian</span>
                <span>{numberFormatter.format(receipt.ringkasan.KEMBALIAN)}</span>
            </div>
        {/if}
    </div>

    <div class="mt-3 flex flex-col items-center">
        <img src="/images/qris.svg" alt="QR DANA" class="qris" />
        <span class="mt-1 caption">Scan untuk bayar DANA</span>
    </div>

    <div class="mt-4 text-right">
        <div>Malang, {receipt.tanggal}</div>
        <div>Penerima,</div>
        <div class="mt-10">(__________________)</div>
    </div>
</div>

<style>
    .nota-dl {
        font-size: 9pt;
        line-height: 1.35;
        font-variant-numeric: tabular-nums;
    }
    .qris {
        width: 28mm;
        height: 28mm;
    }
    .caption {
        font-size: 7pt;
    }
    .total {
        font-size: 12pt;
        font-weight: 400;
    }
    /* A voided sale must never reprint as an ordinary receipt. Solid black on
       white so it survives a 1-bit printer as well as a laser. */
    .void-banner {
        margin-bottom: 2mm;
        border: 1.5pt solid #000;
        padding: 1.5mm 0;
        text-align: center;
        font-size: 12pt;
        font-weight: 800;
        letter-spacing: 0.5mm;
    }
    /* Dot matrix: solid black only, and bigger QR modules so ribbon bleed
       does not run them together. */
    .dot-matrix {
        font-size: 11pt;
        color: #000;
    }
    .dot-matrix .qris {
        width: 40mm;
        height: 40mm;
    }
    .dot-matrix .caption {
        font-size: 9pt;
    }
    .dot-matrix .total {
        font-size: 15pt;
    }
    .rule {
        margin: 2mm 0;
        border-top: 1px dashed #000;
    }
    .dot-matrix :global(th),
    .dot-matrix :global(td) {
        color: #000;
        border-color: transparent;
    }
    .dot-matrix :global(tbody tr) {
        border-color: transparent;
    }
    .dot-matrix :global(thead tr) {
        border-bottom: 1px solid #000;
    }
    @media print {
        .nota-dl {
            width: 98mm;
            /* Without this the browser drops the QRIS and rule fills as
               background decoration when printing. */
            -webkit-print-color-adjust: exact;
            print-color-adjust: exact;
        }
        .nota-dl.dot-matrix {
            width: 100%;
        }
    }
</style>
