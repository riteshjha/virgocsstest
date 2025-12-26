<template>
     <div class="px-4 mb-6">
        <div class="bg-gray-900 rounded-3xl p-5 relative overflow-hidden">
            <!-- Icon -->
            <div class="w-10 h-10 bg-purple-600 rounded-xl flex items-center justify-center mb-3">
                <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 20 20">
                    <path d="M10 3.5a1.5 1.5 0 013 0V4a1 1 0 001 1h3a1 1 0 011 1v3a1 1 0 01-1 1h-.5a1.5 1.5 0 000 3h.5a1 1 0 011 1v3a1 1 0 01-1 1h-3a1 1 0 01-1-1v-.5a1.5 1.5 0 00-3 0v.5a1 1 0 01-1 1H6a1 1 0 01-1-1v-3a1 1 0 00-1-1h-.5a1.5 1.5 0 010-3H4a1 1 0 001-1V6a1 1 0 011-1h3a1 1 0 001-1v-.5z"/>
                </svg>
            </div>
            
            <!-- Illustration -->
            <div class="absolute right-6 top-1/2 -translate-y-1/2">
                <div class="text-5xl opacity-70">🏦</div>
            </div>
            
            <!-- Text Content -->
            <h2 class="text-2xl font-bold mb-1">Birikim<br/>Hesabı</h2>
            <p class="text-gray-400 text-sm mb-4">Hedef belirle, birikim yap..</p>
            
            <!-- Button -->
            <button class="w-full bg-gray-950 rounded-2xl py-3 px-6 flex items-center justify-between hover:bg-black transition">
                <span class="font-semibold">Birikim Hesabı Aç</span>
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
                </svg>
            </button>
        </div>
        
        <!-- Page Indicators -->
        <div class="flex justify-center gap-2 mt-4">
            <div class="w-2 h-2 rounded-full bg-gray-600"></div>
            <div class="w-2 h-2 rounded-full bg-gray-600"></div>
            <div class="w-2 h-2 rounded-full bg-gray-600"></div>
            <div class="w-2 h-2 rounded-full bg-gray-600"></div>
            <div class="w-2 h-2 rounded-full bg-white"></div>
            <div class="w-2 h-2 rounded-full bg-gray-600"></div>
        </div>
    </div>
</template>