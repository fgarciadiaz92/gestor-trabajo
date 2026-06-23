<script>
	import {
		House,
		CalendarDays,
		CircleDollarSign,
		Bell,
		Upload
	} from 'lucide-svelte';

	const menu = [
		{ title: 'Inicio', icon: House, href: '/' },
		{ title: 'Mis Turnos', icon: CalendarDays, href: '/turnos' },
		{ title: 'Propinas', icon: CircleDollarSign, href: '/propinas' },
		{ title: 'Notificar', icon: Bell, href: '/notificar' },
		{ title: 'Cargar Excel', icon: Upload, href: '/excel' }
	];
</script>

<aside class="sidebar">
	<div class="logo">
		<div class="gift">🎀</div>

		<h2>Cashollita</h2>
		<p>Tu asistente de turnos</p>
	</div>

        <nav>
            {#each menu as item (item.href)}
                <a href={item.href} class="menu-item">
                    <svelte:component this={item.icon} size={18} />
                    <span>{item.title}</span>
                </a>
            {/each}
        </nav>

	<div class="footer">
		💕 hecho con cariño
	</div>
</aside>

<style>
	.sidebar {
		width: 260px;
		height: 100vh;
		background: #ef8fa7;
		display: flex;
		flex-direction: column;
		color: white;
	}

	.logo {
		padding: 45px 20px;
		text-align: center;
	}

	.gift {
		font-size: 32px;
		margin-bottom: 12px;
	}

	h2 {
		font-size: 2rem;
		font-weight: 700;
		margin: 0;
	}

	p {
		margin-top: 8px;
		color: rgba(255, 255, 255, 0.8);
		font-size: 0.9rem;
	}

	nav {
		display: flex;
		flex-direction: column;
		gap: 10px;
		padding: 0 18px;
	}

	.menu-item {
		display: flex;
		align-items: center;
		gap: 14px;
		padding: 14px 18px;
		text-decoration: none;
		color: white;
		border: 1px solid rgba(255, 255, 255, 0.25);
		border-radius: 12px;
		background: rgba(255, 255, 255, 0.08);
		transition: 0.2s;
	}

	.menu-item:hover {
		background: rgba(255, 255, 255, 0.16);
	}

	.menu-item span {
		font-weight: 600;
	}

	.footer {
		margin-top: auto;
		padding: 22px;
		text-align: center;
		font-size: 0.85rem;
		color: rgba(255, 255, 255, 0.85);
	}
</style>