<script>
    import * as XLSX from "xlsx";

    let archivo = null;
    let nombreUsuario = "LEPE CARLA ";

    const DIAS = ["LUN", "MAR", "MIÉ", "JUE", "VIE", "SÁB", "DOM"];

    function obtenerHorariosPorNombre(filas, nombreBuscado) {
        const headerRow = filas[2]; // fila 3 (índice 2): LUN, MAR, MIÉ...
        const dateRow   = filas[3]; // fila 4 (índice 3): números de día

        const filaUsuario = filas.find(f =>
            String(f[2] || "").trim().toUpperCase() === nombreBuscado.toUpperCase()
        );

        if (!filaUsuario) {
            console.warn(`No se encontró el colaborador: ${nombreBuscado}`);
            return null;
        }

        const horarios = [];

        headerRow.forEach((encabezado, colIdx) => {
            if (!DIAS.includes(encabezado)) return;

            const valor = filaUsuario[colIdx];
            if (!valor || String(valor).startsWith("=")) return;

            horarios.push({
                dia:     encabezado,
                fecha:   dateRow[colIdx] ?? "",
                horario: valor
            });
        });

        return {
            nombre:   filaUsuario[2],
            cargo:    filaUsuario[3],
            jornada:  filaUsuario[0],
            horarios
        };
    }

    function seleccionarArchivo(event) {
        archivo = event.target.files[0];
        const reader = new FileReader();
        reader.onload = (e) => {
            const datos = new Uint8Array(e.target.result);
            const workbook = XLSX.read(datos, { type: "array" });

            const hoja = workbook.Sheets["Programación"];
            const filas = XLSX.utils.sheet_to_json(hoja, { header: 1 });

            const resultado = obtenerHorariosPorNombre(filas, nombreUsuario);
            console.log(`=== HORARIOS ${nombreUsuario} ===`, resultado);
        };
        reader.readAsArrayBuffer(archivo);
    }
</script>

<div class="dashboard">
    <div class="header">
        <h1>Cargar Planilla 📊</h1>
        <p>Sube el Excel y actualiza todos los horarios</p>
    </div>
    <div class="upload-card">
        <label class="dropzone">
            <input
                type="file"
                accept=".xlsx,.xls,.csv"
                on:change={seleccionarArchivo}
                hidden
            >
            <div class="icon">📄</div>
            <h2>Haz clic o arrastra tu archivo aquí</h2>
            <p>Formatos: .xlsx, .xls, .csv</p>
        </label>
    </div>
    <div class="status">
        <h2>✓ Archivo cargado</h2>
        {#if archivo}
            <div class="file">
                <strong>{archivo.name}</strong>
                <span>{(archivo.size / 1024).toFixed(1)} KB</span>
            </div>
        {:else}
            <p>No hay ningún archivo seleccionado.</p>
        {/if}
    </div>
    <div class="info">
        <h2>¿Qué debe tener el Excel?</h2>
        <ul>
            <li>Columna <strong>Nombre</strong> con el nombre del colaborador.</li>
            <li>Columna <strong>Cargo</strong> (Garzón, Bartender, Cocina, etc.).</li>
            <li>
                Columnas para los días:
                <strong>LUN, MAR, MIÉ, JUE, VIE, SÁB, DOM</strong>.
            </li>
            <li>
                Celdas con horario o las palabras
                <strong>LIBRE</strong> /
                <strong>SALIENTE</strong>.
            </li>
        </ul>
    </div>
</div>

<style>
.dashboard{
    max-width:900px;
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
    margin-top:.4rem;
    color:#956579;
}
.upload-card{
    background:white;
    border:1px solid #f3c7d5;
    border-radius:24px;
    padding:2rem;
    margin-bottom:1.5rem;
}
.dropzone{
    display:flex;
    flex-direction:column;
    align-items:center;
    justify-content:center;
    height:260px;
    border:3px dashed #f3b8ca;
    border-radius:20px;
    cursor:pointer;
    transition:.2s;
}
.dropzone:hover{
    background:#fff7fa;
    border-color:#ef6d91;
}
.icon{
    font-size:4rem;
    margin-bottom:1rem;
}
.dropzone h2{
    margin:.5rem 0;
    color:#5d3145;
}
.dropzone p{
    color:#9b7081;
}
.status{
    background:white;
    border:1px solid #f3c7d5;
    border-radius:24px;
    padding:2rem;
    margin-bottom:1.5rem;
}
.status h2{
    margin-top:0;
    color:#5d3145;
}
.file{
    margin-top:1rem;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:1rem;
    background:#fff7fa;
    border-radius:14px;
    border:1px solid #f3c7d5;
}
.info{
    background:white;
    border:1px solid #f3c7d5;
    border-radius:24px;
    padding:2rem;
}
.info h2{
    margin-top:0;
    color:#5d3145;
}
.info ul{
    margin-top:1.5rem;
    padding-left:1.4rem;
    line-height:2;
    color:#6b4a59;
}
.info strong{
    color:#c94d73;
}
@media(max-width:768px){
    .dropzone{
        height:220px;
    }
    .file{
        flex-direction:column;
        align-items:flex-start;
        gap:.5rem;
    }
}
</style>