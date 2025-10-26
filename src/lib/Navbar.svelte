<!--script-->

<script lang=ts>
    import { onMount } from "svelte";

    let theme: "light" | "dark" = "dark";

    onMount(() => {
        const saved = 
        localStorage.getItem("theme");
        if (saved === "light" || saved === "dark") {
            theme = saved;

            document.documentElement.setAttribute("data-theme", theme === "light" ? "light" : "");
        }
    });

        function toggleTheme() {
        theme = theme === "light" ? "dark" : "light";
        localStorage.setItem("theme", theme);

        document.documentElement.setAttribute("data-theme", theme === "light" ? "light" : "");
    };

    type NavLink = {
        name: string;
        href: string;
    };

    const links: NavLink[] = [
        { name: 'Home', href: '/'},
        {name: 'About', href: '/about'},
        {name: 'Contact', href: '/contact'}
    ];



</script>

<!--index-->

<nav class="navbar">
    <div class="logo">Miyo</div>
    <ul class="nav-links">
        {#each links as link}
        <li><a href="{link.href}">{link.name}</a></li>
        {/each}
    </ul>

    <button class="theme-toggle" on:click={toggleTheme}>
    {theme === 'light' ? '🌞' : '🌙'}
    </button>
</nav>

<!--style-->

<style>
    .navbar {
        width: 100%;
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding: 1rem 2rem;
        box-sizing: border-box;
        background-color: #111;
        color: white;
        border-radius: 12px;
        
    }

    .logo {
        font-weight: bold;
        font-size: 1.2rem;
    }

    .nav-links {
        display: flex;
        gap: 1.5rem;
        list-style: none;
    }

    a {
        color: white;
        text-decoration: none;
        transition: color 0.2s;
    }

    a:hover {
        color: #00bcd4;
    }

    .theme-toggle {
        background: none;
        border: none;
        color: var(--ctp-accent);
        font-size: 1.3rem;
        cursor: pointer;
    }
</style>