<template>
    <!-- Header -->
    <header class="flex items-center justify-between p-4">
        <div class="flex items-center gap-3">
            <!-- Menu Button -->
            <button class="w-14 h-14 bg-gray-800 rounded-2xl flex items-center justify-center">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/>
                </svg>
            </button>
            
            <!-- Messages Button with Badge -->
            <button class="w-14 h-14 bg-gray-800 rounded-2xl flex items-center justify-center relative">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                </svg>
                <span class="absolute -top-1 -right-1 w-5 h-5 bg-red-500 rounded-full text-xs flex items-center justify-center">7</span>
            </button>
        </div>
        
        <!-- Papara Number -->
        <div class="text-gray-400 text-sm">
            Papara No: <span class="text-white">1234567</span>
        </div>
        
        <!-- Profile Button -->
        <button class="w-14 h-14 bg-gray-800 rounded-2xl flex items-center justify-center">
            <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M16 7a4 4 0 11-8 0 4 4 0 018 0zM12 14a7 7 0 00-7 7h14a7 7 0 00-7-7z"/>
            </svg>
        </button>
    </header>
</template>