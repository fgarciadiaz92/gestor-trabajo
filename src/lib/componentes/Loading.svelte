<script>
  let { message = 'Cargando... 🌸', variant = 'inline' } = $props();
</script>

{#if variant === 'inline'}
  <div class="loader-inline">
    <div class="inline-bow-wrap">
      <svg width="38" height="31" viewBox="0 0 110 90" fill="none" aria-hidden="true">
        <ellipse cx="33" cy="38" rx="28" ry="20" fill="var(--pink-200)" transform="rotate(-25 33 38)"/>
        <ellipse cx="33" cy="38" rx="18" ry="12" fill="var(--pink-300)" opacity=".45" transform="rotate(-25 33 38)"/>
        <ellipse cx="77" cy="38" rx="28" ry="20" fill="var(--pink-200)" transform="rotate(25 77 38)"/>
        <ellipse cx="77" cy="38" rx="18" ry="12" fill="var(--pink-300)" opacity=".45" transform="rotate(25 77 38)"/>
        <ellipse cx="55" cy="42" rx="11" ry="10" fill="var(--pink-400)"/>
        <ellipse cx="55" cy="42" rx="5"  ry="5"  fill="var(--pink-500)"/>
        <path d="M49 50 Q38 72 28 78" stroke="var(--pink-200)" stroke-width="5" stroke-linecap="round"/>
        <path d="M61 50 Q72 72 82 78" stroke="var(--pink-200)" stroke-width="5" stroke-linecap="round"/>
      </svg>
    </div>
    <span class="inline-msg">{message}</span>
  </div>

{:else}
  <div class="loader-overlay" class:full={variant === 'full'} class:section={variant === 'section'}>
    <div class="bg-circle c1" aria-hidden="true"></div>
    <div class="bg-circle c2" aria-hidden="true"></div>
    <div class="bg-circle c3" aria-hidden="true"></div>

    <div class="sparkle s1" aria-hidden="true"></div>
    <div class="sparkle s2" aria-hidden="true"></div>
    <div class="sparkle s3" aria-hidden="true"></div>
    <div class="sparkle s4" aria-hidden="true"></div>
    <div class="sparkle s5" aria-hidden="true"></div>

    <div class="loader-center" role="status" aria-live="polite" aria-label={message}>
      <div class="orbit-wrap">
        <div class="orbit" aria-hidden="true">
          <div class="dot"></div>
          <div class="dot"></div>
          <div class="dot"></div>
          <div class="dot"></div>
        </div>
        <div class="bow-wrap" aria-hidden="true">
          <svg width="90" height="74" viewBox="0 0 110 90" fill="none">
            <ellipse cx="33" cy="38" rx="28" ry="20" fill="var(--pink-200)" transform="rotate(-25 33 38)"/>
            <ellipse cx="33" cy="38" rx="18" ry="12" fill="var(--pink-300)" opacity=".45" transform="rotate(-25 33 38)"/>
            <ellipse cx="77" cy="38" rx="28" ry="20" fill="var(--pink-200)" transform="rotate(25 77 38)"/>
            <ellipse cx="77" cy="38" rx="18" ry="12" fill="var(--pink-300)" opacity=".45" transform="rotate(25 77 38)"/>
            <ellipse cx="55" cy="42" rx="11" ry="10" fill="var(--pink-400)"/>
            <ellipse cx="55" cy="42" rx="5"  ry="5"  fill="var(--pink-500)"/>
            <path d="M49 50 Q38 72 28 78" stroke="var(--pink-200)" stroke-width="5" stroke-linecap="round"/>
            <path d="M61 50 Q72 72 82 78" stroke="var(--pink-200)" stroke-width="5" stroke-linecap="round"/>
          </svg>
        </div>
      </div>

      <p class="loader-title">Cash<span>ollita</span></p>
      <p class="loader-msg">{message}</p>

      <div class="progress-track" aria-hidden="true">
        <div class="progress-fill"></div>
      </div>
    </div>
  </div>
{/if}

<style>
  .loader-overlay {
    display: flex;
    align-items: center;
    justify-content: center;
    background: var(--pink-50);
    overflow: hidden;
    position: relative;
  }
  .loader-overlay.full {
    position: fixed;
    inset: 0;
    z-index: 9999;
  }
  .loader-overlay.section {
    width: 100%;
    min-height: 340px;
    border-radius: 24px;
  }

  .bg-circle {
    position: absolute;
    border-radius: 50%;
    background: var(--pink-100);
    opacity: 0.45;
    pointer-events: none;
  }
  .bg-circle.c1 { width: 280px; height: 280px; top: -80px;    left: -80px; }
  .bg-circle.c2 { width: 180px; height: 180px; bottom: -40px;  right: -30px; }
  .bg-circle.c3 { width:  90px; height:  90px; top: 20px;     right: 60px; opacity: 0.25; }

  .sparkle {
    position: absolute;
    width: 7px; height: 7px;
    border-radius: 50%;
    background: var(--pink-300);
    opacity: 0;
    pointer-events: none;
    animation: sparkle-float 3s ease-in-out infinite;
  }
  .sparkle.s1 { left: 15%; bottom: 30%; animation-delay: 0s;    background: var(--pink-200); }
  .sparkle.s2 { left: 72%; bottom: 20%; animation-delay: 0.7s;  width: 5px; height: 5px; }
  .sparkle.s3 { left: 40%; bottom: 10%; animation-delay: 1.4s;  background: var(--pink-400); width: 8px; height: 8px; }
  .sparkle.s4 { left: 88%; bottom: 50%; animation-delay: 0.35s; background: var(--pink-100); }
  .sparkle.s5 { left:  8%; bottom: 60%; animation-delay: 2s;    width: 5px; height: 5px; }

  @keyframes sparkle-float {
    0%   { opacity: 0;   transform: translateY(0)     scale(0); }
    20%  { opacity: 0.8; transform: translateY(-12px)  scale(1); }
    80%  { opacity: 0.5; transform: translateY(-38px)  scale(0.6); }
    100% { opacity: 0;   transform: translateY(-56px)  scale(0); }
  }

  .loader-center {
    position: relative;
    z-index: 2;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 22px;
  }

  .orbit-wrap {
    position: relative;
    width: 130px; height: 130px;
    display: flex;
    align-items: center;
    justify-content: center;
  }

  .orbit {
    position: absolute;
    inset: 0;
    animation: spin 2.4s linear infinite;
  }
  @keyframes spin { to { transform: rotate(360deg); } }

  .dot {
    position: absolute;
    width: 9px; height: 9px;
    border-radius: 50%;
    background: var(--pink-300);
    top: 0; left: 50%; transform: translateX(-50%);
  }
  .dot:nth-child(2) {
    top: 50%; left: auto; right: 0; transform: translateY(-50%);
    background: var(--pink-200); width: 7px; height: 7px;
  }
  .dot:nth-child(3) {
    top: auto; bottom: 0; left: 50%; transform: translateX(-50%);
    background: var(--pink-400);
  }
  .dot:nth-child(4) {
    top: 50%; left: 0; transform: translateY(-50%);
    background: var(--pink-100); width: 6px; height: 6px;
  }

  .bow-wrap {
    position: relative; z-index: 1;
    animation: bow-pulse 1.8s ease-in-out infinite;
  }
  @keyframes bow-pulse {
    0%, 100% { transform: scale(1); }
    50%       { transform: scale(1.09); }
  }

  .loader-title {
    font-size: 22px;
    font-weight: 900;
    color: var(--text-dark);
    letter-spacing: -0.3px;
  }
  .loader-title span { color: var(--pink-400); }

  .loader-msg {
    font-size: 14px;
    font-weight: 700;
    color: var(--text-mid);
    min-height: 22px;
  }

  .progress-track {
    width: 200px; height: 6px;
    background: var(--pink-100);
    border-radius: 99px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    border-radius: 99px;
    background: linear-gradient(90deg, var(--pink-300), var(--pink-400));
    animation: progress 2.2s ease-in-out infinite;
  }
  @keyframes progress {
    0%   { width: 0%;   opacity: 1; }
    70%  { width: 85%;  opacity: 1; }
    90%  { width: 85%;  opacity: 1; }
    100% { width: 100%; opacity: 0; }
  }

  .loader-inline {
    display: inline-flex;
    align-items: center;
    gap: 10px;
  }
  .inline-bow-wrap { animation: bow-pulse 1.8s ease-in-out infinite; }
  .inline-msg {
    font-size: 14px;
    font-weight: 700;
    color: var(--text-mid);
  }
</style>