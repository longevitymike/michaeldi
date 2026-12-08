<script lang="ts">
	import { onMount } from 'svelte';

	let mounted = $state(false);
	let mouseX = $state(50);
	let mouseY = $state(50);

	// Gyroscope parallax
	let tiltX = $state(0);
	let tiltY = $state(0);
	let isMobile = $state(false);

	// Long press easter egg
	let isHolding = $state(false);
	let holdProgress = $state(0);
	let revealed = $state(false);
	let isGlitching = $state(false);
	let holdTimer: ReturnType<typeof setTimeout> | null = null;
	let progressInterval: ReturnType<typeof setInterval> | null = null;

	// Glitch characters for effect
	const glitchChars = '!@#$%^&*()_+-=[]{}|;:,.<>?/~`';
	let glitchText = $state('MICHAEL DI');

	function getRandomChar() {
		return glitchChars[Math.floor(Math.random() * glitchChars.length)];
	}

	function glitchEffect() {
		isGlitching = true;
		const original = 'MICHAEL DI';
		let iterations = 0;

		const interval = setInterval(() => {
			glitchText = original
				.split('')
				.map((char, i) => {
					if (i < iterations) return original[i];
					return getRandomChar();
				})
				.join('');

			iterations += 1/3;

			if (iterations >= original.length) {
				clearInterval(interval);
				glitchText = original;
				isGlitching = false;
			}
		}, 30);
	}

	function hapticFeedback(pattern: number | number[] = 50) {
		if ('vibrate' in navigator) {
			navigator.vibrate(pattern);
		}
	}

	function startHold() {
		if (revealed) return;
		isHolding = true;
		holdProgress = 0;

		// Progress animation (1.5s total)
		progressInterval = setInterval(() => {
			holdProgress += 2;
			if (holdProgress >= 100) {
				clearInterval(progressInterval!);
			}
		}, 30);

		// Trigger after 1.5 seconds
		holdTimer = setTimeout(() => {
			hapticFeedback([50, 50, 100]); // Buzz pattern
			glitchEffect();

			setTimeout(() => {
				revealed = true;
				hapticFeedback(100);

				// Auto-reset after 3s
				setTimeout(() => {
					revealed = false;
				}, 3000);
			}, 600);
		}, 1500);
	}

	function endHold() {
		isHolding = false;
		holdProgress = 0;
		if (holdTimer) clearTimeout(holdTimer);
		if (progressInterval) clearInterval(progressInterval);
	}

	onMount(() => {
		mounted = true;
		isMobile = 'ontouchstart' in window || navigator.maxTouchPoints > 0;

		// Mouse tracking for desktop spotlight
		const handleMouse = (e: MouseEvent) => {
			if (!isMobile) {
				mouseX = (e.clientX / window.innerWidth) * 100;
				mouseY = (e.clientY / window.innerHeight) * 100;
			}
		};

		// Gyroscope for mobile
		const handleOrientation = (e: DeviceOrientationEvent) => {
			if (e.gamma !== null && e.beta !== null) {
				// gamma: left-right tilt (-90 to 90)
				// beta: front-back tilt (-180 to 180)
				tiltX = Math.max(-15, Math.min(15, e.gamma)) / 15; // -1 to 1
				tiltY = Math.max(-15, Math.min(15, e.beta - 45)) / 15; // -1 to 1, adjusted for holding phone

				// Update spotlight position based on tilt
				mouseX = 50 + (tiltX * 30);
				mouseY = 50 + (tiltY * 30);
			}
		};

		window.addEventListener('mousemove', handleMouse);

		// Request permission for iOS 13+
		if (typeof (DeviceOrientationEvent as any).requestPermission === 'function') {
			// Will need user gesture to request
		} else {
			window.addEventListener('deviceorientation', handleOrientation);
		}

		return () => {
			window.removeEventListener('mousemove', handleMouse);
			window.removeEventListener('deviceorientation', handleOrientation);
		};
	});

	// Request gyroscope permission (iOS)
	async function requestGyroPermission() {
		if (typeof (DeviceOrientationEvent as any).requestPermission === 'function') {
			const permission = await (DeviceOrientationEvent as any).requestPermission();
			if (permission === 'granted') {
				window.addEventListener('deviceorientation', (e: DeviceOrientationEvent) => {
					if (e.gamma !== null && e.beta !== null) {
						tiltX = Math.max(-15, Math.min(15, e.gamma)) / 15;
						tiltY = Math.max(-15, Math.min(15, e.beta - 45)) / 15;
						mouseX = 50 + (tiltX * 30);
						mouseY = 50 + (tiltY * 30);
					}
				});
			}
		}
	}
</script>

<main
	class="min-h-screen flex items-center justify-center relative overflow-hidden cursor-crosshair"
	on:click={requestGyroPermission}
>
	<!-- Deep black base -->
	<div class="absolute inset-0 bg-black"></div>

	<!-- Subtle radial spotlight that follows mouse/tilt -->
	<div
		class="absolute inset-0 opacity-30 transition-opacity duration-300"
		class:opacity-0={!mounted}
		style="background: radial-gradient(circle at {mouseX}% {mouseY}%, rgba(255,255,255,0.04) 0%, transparent 50%);"
	></div>

	<!-- Vignette overlay -->
	<div class="absolute inset-0 pointer-events-none" style="background: radial-gradient(ellipse at center, transparent 0%, transparent 40%, rgba(0,0,0,0.8) 100%);"></div>

	<!-- Film grain texture -->
	<div class="absolute inset-0 opacity-[0.04] pointer-events-none"
		style="background-image: url('data:image/svg+xml,%3Csvg viewBox=%220 0 200 200%22 xmlns=%22http://www.w3.org/2000/svg%22%3E%3Cfilter id=%22noise%22%3E%3CfeTurbulence type=%22fractalNoise%22 baseFrequency=%220.65%22 numOctaves=%223%22 stitchTiles=%22stitch%22/%3E%3C/filter%3E%3Crect width=%22100%25%22 height=%22100%25%22 filter=%22url(%23noise)%22/%3E%3C/svg%3E');">
	</div>

	<!-- Flash overlay for reveal -->
	{#if revealed}
		<div class="absolute inset-0 bg-white animate-flash pointer-events-none z-20"></div>
	{/if}

	<!-- Content -->
	<div
		class="relative z-10 text-center select-none"
		style="transform: translate({tiltX * 10}px, {tiltY * 10}px);"
	>
		<!-- Name with long press -->
		<h1
			class="text-[15vw] md:text-[12vw] font-normal tracking-[0.08em] uppercase leading-none transition-all duration-1000 ease-out relative"
			class:opacity-0={!mounted}
			class:translate-y-8={!mounted}
			class:blur-sm={!mounted}
			class:opacity-100={mounted}
			class:translate-y-0={mounted}
			class:blur-0={mounted}
			class:glitch={isGlitching}
			style="font-family: 'Bebas Neue', sans-serif; color: #fff;"
			on:mousedown={startHold}
			on:mouseup={endHold}
			on:mouseleave={endHold}
			on:touchstart={startHold}
			on:touchend={endHold}
			on:touchcancel={endHold}
			role="button"
			tabindex="0"
		>
			{#if isGlitching}
				<span class="glitch-text">{glitchText}</span>
			{:else if revealed}
				<span class="revealed-text text-[4vw] md:text-[2.5vw] tracking-[0.2em]" style="font-family: 'Space Mono', monospace;">You found me.</span>
			{:else}
				Michael Di
			{/if}

			<!-- Hold progress indicator -->
			{#if isHolding && !revealed}
				<div class="absolute -bottom-4 left-1/2 -translate-x-1/2 w-24 h-0.5 bg-white/10 rounded-full overflow-hidden">
					<div
						class="h-full bg-white/60 transition-all duration-100"
						style="width: {holdProgress}%"
					></div>
				</div>
			{/if}
		</h1>

		<p
			class="mt-6 text-sm md:text-base tracking-[0.5em] uppercase transition-all duration-1000 delay-500 ease-out"
			class:opacity-0={!mounted || revealed}
			class:opacity-60={mounted && !revealed}
			style="font-family: 'Space Mono', monospace; color: #fff;"
		>
			Builder
		</p>

		<!-- Revealed subtitle -->
		{#if revealed}
			<p
				class="mt-4 text-xs tracking-[0.3em] uppercase opacity-40 animate-fade-in"
				style="font-family: 'Space Mono', monospace; color: #fff;"
			>
				Builder. US + China.
			</p>
		{/if}

		<p
			class="mt-8 text-sm tracking-[0.15em] transition-all duration-1000 delay-700 ease-out"
			class:opacity-0={!mounted}
			style="font-family: 'Space Mono', monospace; color: #888;"
		>
			Building in public, quietly.
		</p>
		<p class="mt-3 text-sm" style="font-family: 'Space Mono', monospace;">
			<span class="lbl">Now</span><a class="link-main" href="https://chinaciv.ai" rel="noopener">ChinaCiv ↗</a>
			<span class="sep">·</span><a class="link-sub" href="https://github.com/ChinaCivAI/chinaciv" rel="noopener">code</a>
		</p>
		<p class="mt-2 text-sm" style="font-family: 'Space Mono', monospace;">
			<span class="lbl">Also</span><a class="link-main" href="https://roseocean.ai" rel="noopener">RoseOcean ↗</a>
			<span class="sep">·</span><a class="link-main" href="https://neoball.co" rel="noopener">NeoBall ↗</a>
		</p>

		<!-- Subtle accent line -->
		<div
			class="mx-auto mt-10 h-px bg-gradient-to-r from-transparent via-white/20 to-transparent transition-all duration-1000 delay-700"
			class:w-0={!mounted}
			class:w-32={mounted}
		></div>
	</div>

	<!-- Corner accent -->
	<div class="absolute bottom-8 right-8 opacity-20 transition-opacity duration-1000 delay-1000"
		class:opacity-0={!mounted}
		class:opacity-20={mounted}
	>
		<div class="w-px h-16 bg-gradient-to-b from-white/40 to-transparent"></div>
	</div>

	<!-- Mobile hint -->
	{#if isMobile && !revealed && mounted}
		<div class="absolute bottom-8 left-1/2 -translate-x-1/2 text-[10px] tracking-[0.2em] uppercase opacity-20 animate-pulse"
			style="font-family: 'Space Mono', monospace;">
			hold name
		</div>
	{/if}
</main>

<style>
	.link-main { color: #fff; text-decoration: none; position: relative; z-index: 30; cursor: pointer; }
	.lbl { color: #888; font-size: 0.75rem; margin-right: 1rem; display: inline-block; width: 3em; text-align: left; }
	.sep { color: #888; margin: 0 0.6rem; }
	.link-sub { color: #888; font-size: 0.75rem; text-decoration: none; position: relative; z-index: 30; cursor: pointer; }
	.link-main:hover, .link-sub:hover { text-decoration: underline; }
	.link-main:focus-visible, .link-sub:focus-visible { outline: 1px solid #fff; outline-offset: 4px; }
	:global(body) {
		background: #000;
		cursor: crosshair;
	}

	.glitch {
		animation: glitch-shake 0.5s ease-in-out;
	}

	.glitch-text {
		color: #fff;
		text-shadow:
			2px 0 #ff0000,
			-2px 0 #00ffff;
	}

	.revealed-text {
		background: linear-gradient(90deg, #fff, #00f6e0, #fff);
		background-size: 200% 100%;
		-webkit-background-clip: text;
		background-clip: text;
		-webkit-text-fill-color: transparent;
		animation: gradient-shift 3s ease-in-out infinite;
	}

	@keyframes glitch-shake {
		0%, 100% { transform: translateX(0); }
		10% { transform: translateX(-2px) skewX(1deg); }
		20% { transform: translateX(2px) skewX(-1deg); }
		30% { transform: translateX(-2px); }
		40% { transform: translateX(2px); }
		50% { transform: translateX(-1px); }
		60% { transform: translateX(1px); }
	}

	@keyframes gradient-shift {
		0%, 100% { background-position: 0% 50%; }
		50% { background-position: 100% 50%; }
	}

	@keyframes flash {
		0% { opacity: 0.8; }
		100% { opacity: 0; }
	}

	.animate-flash {
		animation: flash 0.3s ease-out forwards;
	}

	@keyframes fade-in {
		from { opacity: 0; transform: translateY(10px); }
		to { opacity: 0.4; transform: translateY(0); }
	}

	.animate-fade-in {
		animation: fade-in 0.5s ease-out forwards;
	}
</style>
