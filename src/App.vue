<template>
   
    <!-- Main Container -->
    <div class="max-w-md mx-auto min-h-screen bg-gray-950 text-white">
        
        <Header />

        <!-- Quick Actions -->
        <QuickActions />

        <!-- Savings Account Card -->
        <Cards />

        <!-- Notification Card -->
        <Notification />

        <!-- Better Papara Experience -->
        <ExperienceCard />

        <!-- Account Movements -->
        <AccountsMovement />

        <!-- Bottom Navigation -->
        <Nav />
    </div>
</template>

<script setup>
    import Header from '@/components/Header.vue'
    import Nav from '@/components/Nav.vue'
    import QuickActions from '@/components/QuickActions.vue'
    import Cards from '@/components/Cards.vue'
    import Notification from '@/components/Notification.vue'
    import ExperienceCard from '@/components/ExperienceCard.vue'
    import AccountsMovement from '@/components/AccountsMovement.vue'
</script>
