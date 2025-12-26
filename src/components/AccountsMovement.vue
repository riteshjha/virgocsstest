<template>
    <div class="px-4 mb-20">
        <div class="flex items-center justify-between mb-4">
            <h3 class="text-gray-400 text-sm uppercase tracking-wide">Hesap Hareketleri</h3>
            <svg class="w-4 h-4 text-gray-400" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
            </svg>
        </div>
        
        <!-- Transaction 1 -->
        <div class="bg-gray-900 rounded-2xl p-4 mb-3 flex items-center gap-4">
            <div class="w-12 h-12 bg-gray-800 rounded-xl flex items-center justify-center flex-shrink-0">
                <img src="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'%3E%3Ccircle cx='50' cy='50' r='40' fill='%23666'/%3E%3C/svg%3E" alt="Hidayet" class="w-full h-full rounded-xl">
            </div>
            <div class="flex-1">
                <h4 class="font-semibold mb-1">Hidayet Salt</h4>
                <p class="text-gray-400 text-sm">FAST Para Transferi</p>
            </div>
            <div class="text-right">
                <p class="text-red-500 font-bold mb-1">₺20.000,00</p>
                <p class="text-gray-400 text-xs">14 Eylül 2025 20:14</p>
            </div>
        </div>
        
        <!-- Transaction 2 -->
        <div class="bg-gray-900 rounded-2xl p-4 flex items-center gap-4">
            <div class="w-12 h-12 bg-green-500 rounded-xl flex items-center justify-center flex-shrink-0">
                <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 20 20">
                    <path d="M10 3.5a1.5 1.5 0 013 0V4a1 1 0 001 1h3a1 1 0 011 1v3a1 1 0 01-1 1h-.5a1.5 1.5 0 000 3h.5a1 1 0 011 1v3a1 1 0 01-1 1h-3a1 1 0 01-1-1v-.5a1.5 1.5 0 00-3 0v.5a1 1 0 01-1 1H6a1 1 0 01-1-1v-3a1 1 0 00-1-1h-.5a1.5 1.5 0 010-3H4a1 1 0 001-1V6a1 1 0 011-1h3a1 1 0 001-1v-.5z"/>
                </svg>
            </div>
            <div class="flex-1">
                <h4 class="font-semibold mb-1">Garanti BBVA</h4>
                <p class="text-gray-400 text-sm">FAST Para Transferi</p>
            </div>
            <div class="text-right">
                <p class="text-green-500 font-bold mb-1">₺20.000,00</p>
                <p class="text-gray-400 text-xs">14 Eylül 2025 20:12</p>
            </div>
        </div>
    </div>
</template>