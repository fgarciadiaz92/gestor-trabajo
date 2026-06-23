<script>
	let fecha = '23-06-2026';
	let monto = '';
	let nota = '';

	const historial = [
		{
			id: 1,
			descripcion: 'Viernes noche ☀️',
			fecha: 'Jun 21',
			monto: '$12.500'
		},
		{
			id: 2,
			descripcion: 'Turno tarde',
			fecha: 'Jun 18',
			monto: '$8.000'
		},
		{
			id: 3,
			descripcion: 'Sábado extra',
			fecha: 'Jun 15',
			monto: '$23.000'
		}
	];
</script>

<div class="dashboard">

	<div class="header">
		<h1>Mis Propinas 💸</h1>
		<p>Registra y controla tus propinas del día</p>
	</div>

	<div class="card">

		<h2>＋ Agregar propina del día</h2>

		<div class="grid">

			<div class="field">
				<label>Fecha</label>
				<input bind:value={fecha} type="text">
			</div>

			<div class="field">
				<label>Monto ($)</label>
				<input bind:value={monto} type="number" placeholder="Ej: 8500">
			</div>

		</div>

		<div class="field">
			<label>Nota (opcional)</label>
			<input
				bind:value={nota}
				type="text"
				placeholder="Ej: viernes noche, mucho movimiento">
		</div>

		<button>Guardar propina</button>

	</div>

	<div class="card">

		<h2>💰 Historial</h2>

		<div class="history">

			{#each historial as item (item.id)}

				<div class="history-item">

					<div>
						<h3>{item.descripcion}</h3>
						<small>{item.fecha}</small>
					</div>

					<span>{item.monto}</span>

				</div>

			{/each}

			<div class="total">

				<div>
					💰 <strong>Total del mes</strong>
				</div>

				<h2>$43.500</h2>

			</div>

		</div>

	</div>

</div>

<style>
	.dashboard{
		max-width:1000px;
		margin:auto;
	}

	.header{
		margin-bottom:2rem;
	}

	.header h1{
		font-size:2.4rem;
		color:#5a3146;
		margin-bottom:.3rem;
	}

	.header p{
		color:#9b5d73;
		font-size:1.1rem;
	}

	.card{
		background:#fff;
		border:1px solid #f4c9d8;
		border-radius:26px;
		padding:2rem;
		margin-bottom:2rem;
	}

	.card h2{
		margin-bottom:1.8rem;
		color:#5a3146;
		font-size:1.5rem;
	}

	.grid{
		display:grid;
		grid-template-columns:1fr 1fr;
		gap:1.5rem;
	}

	.field{
		display:flex;
		flex-direction:column;
		margin-bottom:1.4rem;
	}

	label{
		margin-bottom:.5rem;
		font-weight:600;
		color:#9b4f69;
	}

	input{
		padding:15px;
		border:1px solid #f0bfd0;
		border-radius:12px;
		font-size:1rem;
		background:#fff;
		outline:none;
	}

	input:focus{
		border-color:#f06d91;
	}

	button{
		margin-top:.5rem;
		background:#f06d91;
		color:white;
		border:none;
		padding:15px 28px;
		border-radius:12px;
		font-weight:600;
		cursor:pointer;
		transition:.2s;
	}

	button:hover{
		background:#eb5f87;
	}

	.history{
		display:flex;
		flex-direction:column;
		gap:1rem;
	}

	.history-item{
		display:flex;
		justify-content:space-between;
		align-items:center;
		padding:1.5rem;
		border:1px solid #f3c7d6;
		border-radius:18px;
		background:#fff7fa;
	}

	.history-item h3{
		margin:0;
		font-weight:600;
		color:#5a3146;
	}

	.history-item small{
		color:#8f7280;
	}

	.history-item span{
		font-size:2rem;
		font-weight:700;
		color:#f05d83;
	}

	.total{
		margin-top:.5rem;
		padding:1.8rem 2rem;
		background:#f56f94;
		color:white;
		border-radius:20px;
		display:flex;
		justify-content:space-between;
		align-items:center;
	}

	.total h2{
		color:white;
		margin:0;
		font-size:3rem;
	}

	@media(max-width:768px){

		.grid{
			grid-template-columns:1fr;
		}

		.history-item{
			flex-direction:column;
			align-items:flex-start;
			gap:1rem;
		}

		.total{
			flex-direction:column;
			gap:1rem;
		}

		.total h2{
			font-size:2rem;
		}

	}
</style>