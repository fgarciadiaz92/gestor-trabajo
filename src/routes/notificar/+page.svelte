<script>
	let canal = 'gmail';

	const canales = [
		{
			id: 'gmail',
			icon: '📧',
			nombre: 'Gmail',
			desc: 'Enviar por correo'
		},
		{
			id: 'telegram',
			icon: '✈️',
			nombre: 'Telegram',
			desc: 'Bot de Telegram'
		},
		{
			id: 'whatsapp',
			icon: '💬',
			nombre: 'WhatsApp',
			desc: 'Mensaje directo'
		},
		{
			id: 'copiar',
			icon: '📋',
			nombre: 'Copiar',
			desc: 'Al portapapeles'
		}
	];

	let destinatario = '';
	let semana = 'Semana 4 (27 Jun - 2 Jul)';
	let mensaje = '';

	const horario = [
		'🗓️ Lun 27: Libre',
		'🗓️ Mar 28: Libre',
		'🗓️ Mié 29: Libre',
		'⏰ Jue 30: 13:30 → 19:00',
		'🗓️ Vie 31: Libre',
		'⏰ Sáb 1: 12:00 → 20:00',
		'⏰ Dom 2: 12:00 → 20:00'
	];
</script>

<div class="dashboard">

	<div class="header">
		<h1>Notificar 💌</h1>
		<p>Envía tu horario por el canal que quieras</p>
	</div>

	<div class="card">

		<h2>✈ ¿Por dónde enviamos?</h2>

		<div class="channels">

			{#each canales as item (item.id)}

				<button
					class:selected={canal === item.id}
					on:click={() => canal = item.id}>

					<div class="emoji">{item.icon}</div>

					<div>
						<h3>{item.nombre}</h3>
						<p>{item.desc}</p>
					</div>

				</button>

			{/each}

		</div>

		<div class="field">
			<label>Destinatario / Contacto</label>
			<input
				bind:value={destinatario}
				placeholder="correo@ejemplo.com o número">
		</div>

		<div class="field">
			<label>Semana a enviar</label>
			<select bind:value={semana}>
				<option>Semana 4 (27 Jun - 2 Jul)</option>
				<option>Semana 5</option>
			</select>
		</div>

		<div class="field">
			<label>Mensaje extra (opcional)</label>

			<input
				bind:value={mensaje}
				placeholder="Ej: Recuerden avisar si hay cambios 🌸">
		</div>

		<button class="send">
			✈ Enviar horario
		</button>

	</div>

	<div class="card">

		<h2>👁 Vista previa del mensaje</h2>

		<div class="preview">

			<h3>🌸 Horario Semana 4</h3>

			<p>📌 Valentina Acuña · Garzón</p>

			<br>

			{#each horario as dia (dia)}
				<div>{dia}</div>
			{/each}

			<br>

			<p>💕 Enviado desde Cashollita</p>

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
	margin:0;
	color:#5d3145;
	font-size:2.3rem;
}

.header p{
	margin-top:.5rem;
	color:#9c6075;
}

.card{
	background:white;
	border:1px solid #f3c8d7;
	border-radius:26px;
	padding:2rem;
	margin-bottom:2rem;
}

.card h2{
	margin-bottom:1.5rem;
	color:#5d3145;
}

.channels{
	display:grid;
	grid-template-columns:repeat(2,1fr);
	gap:1rem;
	margin-bottom:2rem;
}

.channels button{

	display:flex;
	align-items:center;
	gap:1rem;

	padding:1rem;

	background:#fff8fa;

	border:1px solid #efbfd0;

	border-radius:16px;

	cursor:pointer;

	text-align:left;

	transition:.2s;
}

.channels button:hover{
	border-color:#f06d91;
}

.selected{
	background:#ffeaf1 !important;
	border:2px solid #f06d91 !important;
}

.emoji{
	font-size:2rem;
}

.channels h3{
	margin:0;
	color:#5d3145;
}

.channels p{
	margin:.3rem 0 0;
	font-size:.9rem;
	color:#8d6b78;
}

.field{
	display:flex;
	flex-direction:column;
	margin-bottom:1.3rem;
}

label{
	margin-bottom:.5rem;
	font-weight:600;
	color:#9c5d72;
}

input,
select{
	padding:14px;
	font-size:1rem;
	border-radius:12px;
	border:1px solid #efbfd0;
	outline:none;
}

input:focus,
select:focus{
	border-color:#f06d91;
}

.send{

	margin-top:.5rem;

	background:#f06d91;

	color:white;

	border:none;

	padding:14px 24px;

	border-radius:12px;

	font-size:1rem;

	font-weight:600;

	cursor:pointer;
}

.preview{

	background:#fff6f9;

	border:1px solid #f3d0db;

	border-radius:18px;

	padding:2rem;

	line-height:2;

	color:#63384a;
}

.preview h3{
	margin-top:0;
}

@media(max-width:768px){

	.channels{
		grid-template-columns:1fr;
	}

}

</style>