<template>
    <div class="px-4 mb-6">
        <div class="bg-gray-900 rounded-3xl p-4 flex items-start gap-4 relative">
            <!-- Icon -->
            <div class="w-12 h-12 bg-orange-500 rounded-xl flex items-center justify-center flex-shrink-0">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 16l4.586-4.586a2 2 0 012.828 0L16 16m-2-2l1.586-1.586a2 2 0 012.828 0L20 14m-6-6h.01M6 20h12a2 2 0 002-2V6a2 2 0 00-2-2H6a2 2 0 00-2 2v12a2 2 0 002 2z"/>
                </svg>
            </div>
            
            <!-- Notification Badge -->
            <div class="absolute -top-2 -right-2 w-8 h-8 bg-red-500 rounded-full flex items-center justify-center text-sm font-bold">5</div>
            
            <!-- Content -->
            <div class="flex-1">
                <p class="text-gray-400 text-xs mb-1">Bugün 06:00</p>
                <h3 class="font-semibold mb-1">Aylık hesap özetin oluşturuldu.</h3>
                <p class="text-gray-400 text-sm">Eylül ayında neler yaptığını görmek için tıkla</p>
            </div>
        </div>
    </div>
</template>