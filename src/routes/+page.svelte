<script>
	const stats = [
		{
			icon: '🗓️',
			value: 5,
			label: 'Turnos esta semana'
		},
		{
			icon: '💰',
			value: '$43.500',
			label: 'Propinas del mes'
		},
		{
			icon: '⭐',
			value: '44h',
			label: 'Horas semanales'
		}
	];
</script>

<div class="dashboard">

	<header class="header">
		<h1>Hola, Cashollita! 🌸</h1>
		<p>Semana 4 · <strong>Lunes 27</strong></p>
	</header>

	<div class="stats">
		{#each stats as stat (stat.label)}
			<div class="stat-card">
				<div class="icon">{stat.icon}</div>

				<h2>{stat.value}</h2>

				<p>{stat.label}</p>
			</div>
		{/each}
	</div>

	<div class="card">
		<h2>🕒 Turno de hoy</h2>

		<div class="today">
			<div class="hour">
				<h3>19:30</h3>
				<span>Entrada</span>
			</div>

			<div class="arrow">→</div>

			<div class="hour">
				<h3>06:00</h3>
				<span>Salida</span>
			</div>

			<div class="badge">
				Turno noche
			</div>
		</div>
	</div>

	<div class="card">
		<h2>📅 Semana completa</h2>

		<table>
			<tbody>
				<tr>
					<td>LUN</td>
					<td>LIBRE</td>
					<td><span class="free">Libre</span></td>
				</tr>

				<tr>
					<td>MAR</td>
					<td>20:30 a 04:30</td>
					<td><span class="work">Turno</span></td>
				</tr>

				<tr>
					<td>MIÉ</td>
					<td>20:00 a 05:30</td>
					<td><span class="work">Turno</span></td>
				</tr>

				<tr>
					<td>JUE</td>
					<td>21:00 a 06:30</td>
					<td><span class="work">Turno</span></td>
				</tr>

				<tr>
					<td>VIE</td>
					<td>21:00 a 06:30</td>
					<td><span class="work">Turno</span></td>
				</tr>

				<tr>
					<td>SÁB</td>
					<td>LIBRE</td>
					<td><span class="free">Libre</span></td>
				</tr>

				<tr>
					<td>DOM</td>
					<td>LIBRE</td>
					<td><span class="free">Libre</span></td>
				</tr>
			</tbody>
		</table>

	</div>

</div>

<style>
	.dashboard{
		max-width:1100px;
		margin:auto;
	}

	.header h1{
		font-size:2.2rem;
		color:#5a3045;
		margin-bottom:.3rem;
	}

	.header p{
		color:#7d5c69;
		margin-bottom:2rem;
	}

	.stats{
		display:grid;
		grid-template-columns:repeat(3,1fr);
		gap:1.5rem;
		margin-bottom:2rem;
	}

	.stat-card{
		background:white;
		border:1px solid #f3c6d2;
		border-radius:22px;
		padding:2rem;
		text-align:center;
	}

	.icon{
		font-size:2rem;
		margin-bottom:.8rem;
	}

	.stat-card h2{
		color:#f06d91;
		font-size:2.2rem;
		margin:.3rem 0;
	}

	.stat-card p{
		color:#6d4959;
	}

	.card{
		background:white;
		border:1px solid #f3c6d2;
		border-radius:24px;
		padding:2rem;
		margin-bottom:2rem;
	}

	.today{
		display:flex;
		align-items:center;
		justify-content:space-between;
		margin-top:2rem;
	}

	.hour{
		width:120px;
		height:90px;
		background:#f8d3df;
		border-radius:18px;
		display:flex;
		flex-direction:column;
		justify-content:center;
		align-items:center;
	}

	.hour h3{
		color:#ef6a90;
		font-size:2rem;
		margin:0;
	}

	.arrow{
		font-size:2rem;
		color:#ef6a90;
	}

	.badge{
		background:#f8d3df;
		padding:.7rem 1.2rem;
		border-radius:999px;
		color:#8b4763;
		font-weight:600;
	}

	table{
		width:100%;
		border-collapse:collapse;
		margin-top:1.5rem;
	}

	td{
		padding:1rem;
		border-bottom:1px solid #f3d7df;
	}

	.free,
	.work{
		padding:.4rem 1rem;
		border-radius:999px;
		font-size:.85rem;
		font-weight:600;
	}

	.free{
		background:#dff2dc;
		color:#3d8b4b;
	}

	.work{
		background:#ffd6e3;
		color:#c45077;
	}
</style>