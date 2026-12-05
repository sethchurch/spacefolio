<template>
  <canvas class="about-planet" aria-hidden="true" />
</template>

<script>
import * as THREE from 'three';

const PLANET_RADIUS = 1.6;
// orientation of the ring plane: tipped toward the viewer, then leaned over like the old illustration
const BASE_TILT_X = 0.42;
const BASE_TILT_Z = 0.95;

export default {
  name: 'AboutPlanet',
  mounted() {
    const canvas = this.$el;
    const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

    // soft white dot fading to transparent, used for the ring dust and the planet's halo
    const createGlowTexture = () => {
      const size = 64;
      const glowCanvas = document.createElement('canvas');
      glowCanvas.width = glowCanvas.height = size;
      const ctx = glowCanvas.getContext('2d');
      const gradient = ctx.createRadialGradient(size / 2, size / 2, 0, size / 2, size / 2, size / 2);
      gradient.addColorStop(0, 'rgba(255, 255, 255, 1)');
      gradient.addColorStop(0.4, 'rgba(255, 255, 255, 0.35)');
      gradient.addColorStop(1, 'rgba(255, 255, 255, 0)');
      ctx.fillStyle = gradient;
      ctx.fillRect(0, 0, size, size);
      return new THREE.CanvasTexture(glowCanvas);
    };

    // stylized gas giant surface: flat bands with wavy edges, a few storm ovals and one big spot
    const createPlanetTexture = () => {
      const surface = document.createElement('canvas');
      surface.width = 1024;
      surface.height = 512;
      const ctx = surface.getContext('2d');
      const { width, height } = surface;
      const shades = ['#f29702', '#e58b00', '#f5a31c', '#da8200', '#f7ae35'];

      // never the same shade twice in a row, so every band edge is visible
      let shadeIndex = 0;
      const nextShade = () => {
        shadeIndex = (shadeIndex + 1 + Math.floor(Math.random() * (shades.length - 1))) % shades.length;
        return shades[shadeIndex];
      };

      const oval = (x, y, radiusX, radiusY, color) => {
        ctx.fillStyle = color;
        ctx.beginPath();
        ctx.ellipse(x, y, radiusX, radiusY, 0, 0, Math.PI * 2);
        ctx.fill();
      };

      ctx.fillStyle = shades[0];
      ctx.fillRect(0, 0, width, height);

      // each band is painted from its wavy top edge down to the bottom, covering the one before it
      for (let y = 20 + Math.random() * 30; y < height; y += 22 + Math.random() * 48) {
        // whole number of waves across the width, so the edge lines up at the texture seam
        const waves = 2 + Math.floor(Math.random() * 4);
        const waveHeight = 2 + Math.random() * 6;
        const phase = Math.random() * Math.PI * 2;

        ctx.fillStyle = nextShade();
        ctx.beginPath();
        ctx.moveTo(0, height);
        for (let x = 0; x <= width; x += 8) {
          ctx.lineTo(x, y + Math.sin((x / width) * Math.PI * 2 * waves + phase) * waveHeight);
        }
        ctx.lineTo(width, height);
        ctx.fill();
      }

      // storms are kept away from the left/right edges so none is cut by the texture seam
      for (let i = 0; i < 7; i++) {
        oval(
          120 + Math.random() * (width - 240), height * (0.2 + Math.random() * 0.6),
          26 + Math.random() * 44, 6 + Math.random() * 9, nextShade()
        );
      }

      // the big spot: dark oval with a lighter eye
      const spotX = 200 + Math.random() * (width - 400);
      const spotY = height * (0.56 + Math.random() * 0.1);
      oval(spotX, spotY, 74, 34, '#cf6f08');
      oval(spotX, spotY, 46, 18, '#f7ae35');

      return new THREE.CanvasTexture(surface);
    };

    // Int Number Number Texture -> THREE.Points
    // scatters glittering dust across the ring plane between the two radii
    const createRingDust = (count, innerRadius, outerRadius, texture) => {
      const positions = new Float32Array(count * 3);
      for (let i = 0; i < count; i++) {
        const angle = Math.random() * Math.PI * 2;
        const radius = innerRadius + Math.random() * (outerRadius - innerRadius);
        positions[i * 3] = Math.cos(angle) * radius;
        positions[i * 3 + 1] = (Math.random() - 0.5) * 0.06;
        positions[i * 3 + 2] = Math.sin(angle) * radius;
      }
      const geometry = new THREE.BufferGeometry();
      geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
      const material = new THREE.PointsMaterial({
        map: texture, color: 0x9fd0ff, size: 0.07, transparent: true, opacity: 0.9,
        blending: THREE.AdditiveBlending, depthWrite: false
      });
      return new THREE.Points(geometry, material);
    };

    const renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: true });
    const pixelRatio = Math.min(window.devicePixelRatio, 2);
    renderer.setPixelRatio(pixelRatio);

    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(35, 1, 0.1, 100);
    camera.position.z = 15;

    // soft light from the upper left, with plenty of ambient so the shading stays gentle
    const light = new THREE.DirectionalLight(0xfff1dc, 0.7);
    light.position.set(-4, 3, 6);
    scene.add(light, new THREE.AmbientLight(0xffffff, 0.65));

    // everything that shares the ring plane's tilt
    const system = new THREE.Group();
    system.rotation.order = 'ZXY';
    system.rotation.set(BASE_TILT_X, 0, BASE_TILT_Z);
    scene.add(system);

    const glowTexture = createGlowTexture();

    const planet = new THREE.Mesh(
      new THREE.SphereGeometry(PLANET_RADIUS, 64, 64),
      new THREE.MeshLambertMaterial({ map: createPlanetTexture() })
    );
    system.add(planet);

    const halo = new THREE.Sprite(new THREE.SpriteMaterial({
      map: glowTexture, color: 0xf29702, transparent: true, opacity: 0.3,
      blending: THREE.AdditiveBlending, depthWrite: false
    }));
    halo.scale.setScalar(PLANET_RADIUS * 3.1);
    // drawn before the other see-through things, otherwise it tints the ring where the ring passes in front
    halo.renderOrder = -1;
    scene.add(halo);

    // two solid ring bands with one gap between them: [inner, outer, color], radii in planet radii
    const bands = [[1.45, 1.95, 0x147de2], [2.02, 2.42, 0x1670c8]];
    for (const [inner, outer, color] of bands) {
      const band = new THREE.Mesh(
        new THREE.RingGeometry(inner * PLANET_RADIUS, outer * PLANET_RADIUS, 128),
        new THREE.MeshBasicMaterial({ color, side: THREE.DoubleSide })
      );
      band.rotation.x = -Math.PI / 2;
      system.add(band);
    }

    // two dust layers so the inner part of the ring can turn faster than the outer part
    const innerDust = createRingDust(120, 1.45 * PLANET_RADIUS, 1.95 * PLANET_RADIUS, glowTexture);
    const outerDust = createRingDust(120, 2.02 * PLANET_RADIUS, 2.42 * PLANET_RADIUS, glowTexture);
    system.add(innerDust, outerDust);

    // the moon hangs off a pivot at the planet's centre; turning the pivot moves it around its orbit
    // it orbits in the gap between the planet and the ring, so it can never leave the frame
    const moonPivot = new THREE.Group();
    const moon = new THREE.Mesh(
      new THREE.SphereGeometry(0.13, 24, 24),
      new THREE.MeshLambertMaterial({ color: 0xe6edf5 })
    );
    moon.position.x = 1.22 * PLANET_RADIUS;
    moonPivot.add(moon);
    system.add(moonPivot);

    const mouse = new THREE.Vector2();
    const onMouseMove = (event) => {
      mouse.set((event.clientX / window.innerWidth) * 2 - 1, (event.clientY / window.innerHeight) * 2 - 1);
    };
    if (!reduceMotion) window.addEventListener('mousemove', onMouseMove);

    // don't spend GPU time while the planet is scrolled out of view
    let visible = true;
    const observer = new IntersectionObserver(([entry]) => { visible = entry.isIntersecting; });
    observer.observe(canvas);

    let frame;
    const render = (time) => {
      frame = requestAnimationFrame(render);
      if (!visible) return;

      time = reduceMotion ? 0 : time * 0.001;

      // keep the drawing buffer matched to the canvas' size on screen
      const width = canvas.clientWidth;
      const height = canvas.clientHeight;
      if (width && height && (canvas.width !== Math.floor(width * pixelRatio) || canvas.height !== Math.floor(height * pixelRatio))) {
        renderer.setSize(width, height, false);
        camera.aspect = width / height;
        camera.updateProjectionMatrix();
      }

      planet.rotation.y = time * 0.12;
      innerDust.rotation.y = time * 0.07;
      outerDust.rotation.y = time * 0.04;
      moonPivot.rotation.y = time * 0.45;

      // slow bob, and lean toward the mouse
      system.position.y = Math.sin(time * 0.6) * 0.08;
      system.rotation.x += (BASE_TILT_X + mouse.y * 0.25 - system.rotation.x) * 0.04;
      system.rotation.z += (BASE_TILT_Z - mouse.x * 0.2 - system.rotation.z) * 0.04;
      halo.position.copy(system.position);

      renderer.render(scene, camera);
    };
    frame = requestAnimationFrame(render);

    this.$once('hook:beforeDestroy', () => {
      cancelAnimationFrame(frame);
      window.removeEventListener('mousemove', onMouseMove);
      observer.disconnect();
      renderer.dispose();
    });
  }
}
</script>

<style lang="scss" scoped>
  .about-planet {
    display: block;
    width: 100%;
    aspect-ratio: 4 / 5;
  }
</style>
