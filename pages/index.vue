<template>
  <div class="landing-container">
    <!-- Header -->
    <section class="section landing">
      <div class="container">
        <header class="landing__header">
          <h1 class="landing__header-text">
            Hey,
            <br />
            <span class="landing__name"
              >I'm Seth<span class="text--orange">.</span></span
            >
            <br />
            <div class="landing__subheader text--blue">{{ this.jobTitle }}</div>
          </h1>
          <a class="landing__link" href="/contact"
            ><button class="landing__btn btn--orange btn--outline">
              Contact Me!
            </button></a
          >
        </header>
      </div>
      <canvas class="landing__canvas" id="landingCanvas" />
    </section>
    <!-- Header End -->

    <!-- Portfolio Section -->
    <section class="section landing-portfolio">
      <div class="container">
        <div class="landing-portfolio__header">
          <SectionBody class="section__header" title="My Portfolio">
            <p>
              Here's a few highlights from projects I've worked on over the
              years. Interested in seeing more? Check out
              <a class="section__work-link" href="/work">my work</a> page.
            </p>
          </SectionBody>

          <a
            href="/work"
            class="landing-portfolio__work-btn btn--orange btn--outline"
            >See more</a
          >
        </div>

        <PortfolioPlanet
          :planet="true"
          :skills="['Next.js', 'React', 'TailwindCSS', 'OpenAI']"
          title="Project Spellbook"
          desc="Project Spellbook is a full-stack web application designed to enhance the Dungeons & Dragons experience by simplifying character creation. Utilizing OpenAI's language model, it offers intelligent feature suggestions, allowing players to generate and store characters with efficiency."
          imgSrc="/projectSpellbook.png"
          gitLink="https://project-spellbook.vercel.app/"
        />

        <PortfolioPlanet
          :planet="true"
          :skills="['Xamarin', 'C#', 'SQLite']"
          title="Course Tracker Mobile"
          desc="Course Tracker Mobile is a C# native Android app developed with Xamarin Forms, providing students with a robust tool for managing their courses and deadlines. Its intuitive interface makes tracking academic responsibilities straightforward and reliable."
          imgSrc="/courseTracker.png"
          gitLink="https://github.com/sethchurch/Course-Tracker-Mobile"
        />

        <PortfolioPlanet
          :planet="true"
          :skills="['Discord.JS', 'Javascript', 'MongoDB']"
          title="Torchbearer Armory Bot"
          desc="The Torchbearer Armory Bot is a Discord.js application that streamlines inventory management for Dungeons & Dragons community servers. It's programmed to offer organized, user-friendly inventory tracking, enhancing the gameplay experience."
          imgSrc="/armory.png"
          gitLink="https://github.com/sethchurch/discord-armory-5e"
        />

        <PortfolioPlanet
          :planet="true"
          :skills="['Vue.JS', 'SASS', 'GraphQL']"
          title="Community Leaderboard"
          desc="The Community Leaderboard web app is engineered to accurately track and display gaming scores from community servers. It integrates seamlessly with game server APIs to provide a real-time competitive landscape for players."
          imgSrc="https://i.imgur.com/vbsylK9.png"
          gitLink="https://github.com/sethchurch/bb-leaderboards"
        />
      </div>
    </section>
    <!-- Portfolio Section End -->

    <!-- About Section -->
    <section class="section landing-about">
      <div class="container">
        <AboutSection class="section__header" />
      </div>
    </section>
    <!-- About Section End -->

    <!-- Contact Section -->
    <section class="section landing-contact">
      <div class="container">
        <SectionBody class="section__header" title="Contact Me">
          <p>
            If you're looking to collaborate on a project, get in touch about a
            position, or say hi, feel free to use the form below. I'll be in
            touch with you as soon as I can.
          </p>
        </SectionBody>

        <ContactForm class="landing-contact__form" />
      </div>
    </section>
    <!-- Contact Section  End -->

    <!-- Footer -->
    <footer class="footer">
      <p>Designed and Developed By Seth Church</p>
    </footer>
    <!-- Footer End -->
  </div>
</template>

<script>
import * as THREE from 'three';

export default {
  name: 'IndexPage',
  methods: {
    // THREE.JS Landing Page Scenes 
    generateOrbitalScene() {
      let mouse = new THREE.Vector2();
      document.addEventListener('mousemove', (event) => {
        event.preventDefault();
        mouse.x = (event.clientX / window.innerWidth) * 2 - 1;
        mouse.y = -(event.clientY / window.innerHeight) * 2 + 1;
      }, false);

      class CustomCircleCurve extends THREE.Curve {
        constructor( scale = 1 ) {
          super();
          this.scale = scale;
        }

        getPoint( t, optionalTarget = new THREE.Vector3() ) {
          const tx = Math.cos( 2 * Math.PI * t );
          const ty = Math.sin( 2 * Math.PI * t );
          const tz = 0;
          return optionalTarget.set( tx, ty, tz ).multiplyScalar( this.scale );
        }
      }

      // Int -> THREE.Mesh[] Int[]
      // produces a number of rings based on the given int

      const getRingList = n => {
        let ringArray = [];
        let ringRadArray = [];

        for (let i = 2; i < n + 2; i++) {
          const radius = i + (i * (i / 5));

          const path = new CustomCircleCurve(radius);
          const geometry = new THREE.TubeGeometry( path, 96, 0.015, 8, false );
          const material = new THREE.MeshBasicMaterial({color: 0x1F3B58}); 
        
          material.transparent = true;
          material.opacity = 1 / i;

          const ring = new THREE.Mesh( geometry, material);

          ringRadArray.push(radius);
          ringArray.push(ring);
        }

        return [ringArray, ringRadArray];
      }

      const createSphere = (radius, material) => {
        const geometry = new THREE.SphereGeometry(radius, 30, 30);
        const sphere = new THREE.Mesh( geometry, material);
        return sphere;
      }

      // soft white dot fading to transparent, shared by the sun's glow and the stars
      const createGlowTexture = () => {
        const size = 128;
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
      }

      // Int Texture -> THREE.Points
      // scatters faint stars on a shell far outside the rings
      const createStars = (count, texture) => {
        const positions = new Float32Array(count * 3);
        const colors = new Float32Array(count * 3);
        const star = new THREE.Vector3();

        for (let i = 0; i < count; i++) {
          star.randomDirection().multiplyScalar(50 + Math.random() * 40);
          star.toArray(positions, i * 3);
          // random brightness so the field doesn't look uniform
          colors.fill(0.3 + Math.random() * 0.7, i * 3, i * 3 + 3);
        }

        const geometry = new THREE.BufferGeometry();
        geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
        geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));
        const material = new THREE.PointsMaterial({
          map: texture, color: 0xa9c8ff, vertexColors: true, size: 4, sizeAttenuation: false,
          transparent: true, opacity: 0.9, depthWrite: false
        });
        return new THREE.Points(geometry, material);
      }

      const canvas = document.querySelector('#landingCanvas');
      const renderer = new THREE.WebGLRenderer({canvas, antialias: true});
      const scene = new THREE.Scene();
      const camera = new THREE.PerspectiveCamera( 75, 2, 0.1, 100);
      const pixelRatio = Math.min(window.devicePixelRatio, 2);

      renderer.setClearColor(0x0b0c0d);
      renderer.setPixelRatio(pixelRatio);
      camera.position.set(2, -3, 5)

      const [rings, ringsRadius] = getRingList(15);
      const glowTexture = createGlowTexture();

      const sunMesh = createSphere(1.4, new THREE.MeshBasicMaterial({color: 0xd88b0f}));
      const sunGlow = new THREE.Sprite(new THREE.SpriteMaterial({
        map: glowTexture, color: 0xd88b0f, transparent: true, opacity: 0.4,
        blending: THREE.AdditiveBlending, depthWrite: false
      }));
      const SUN_GLOW_SIZE = 4.3;
      sunMesh.add(sunGlow);
      // the sun lights the planets; ambient is kept high so the night side is only a soft shade darker
      sunMesh.add(new THREE.PointLight(0xffe9c4, 0.75));
      scene.add(new THREE.AmbientLight(0xffffff, 0.65));

      const stars = createStars(500, glowTexture);

      // Int Number Color Number -> THREE.Mesh
      // puts a planet on the given ring; it is a child of the ring so it follows the ring's wobble
      const createPlanet = (ringIndex, radius, color, phase) => {
        const planet = createSphere(radius, new THREE.MeshLambertMaterial({color}));
        const orbit = ringsRadius[ringIndex];
        // outer planets orbit slower (Kepler's third law)
        planet.userData = { orbit, phase, speed: Math.pow(ringsRadius[0] / orbit, 1.5) };
        rings[ringIndex].add(planet);
        return planet;
      }

      const planets = [
        createPlanet(0, 0.2, 0x2a6cb0, 0),
        createPlanet(1, 0.32, 0xa76b0b, 2.2),
        createPlanet(2, 0.26, 0x1670c8, 4.4),
      ];

      const planetRing = new THREE.Mesh(
        new THREE.RingGeometry(0.4, 0.55, 48),
        new THREE.MeshBasicMaterial({color: 0x1C91FF, side: THREE.DoubleSide, transparent: true, opacity: 0.35})
      );
      // tilted away from the camera so it reads as a thin ellipse rather than a circle
      planetRing.rotation.set(-0.5, 0.3, 0);
      planets[2].add(planetRing);

      scene.add(sunMesh);
      scene.add(stars);

      for (let ring of rings) {
        scene.add(ring);
      }

      const CAM_OFFSET_X = 1;
      const CAM_OFFSET_Y = -4;
      const SUN_LERP_SPEED = 0.05;
      const CAMERA_LERP_SPEED = 0.02;

      function render(time) {
        // page was left: free the WebGL context instead of rendering to a detached canvas forever
        if (!canvas.isConnected) return renderer.dispose();

        time *= 0.001;

        // keep the drawing buffer matched to the canvas' size on screen so the scene stays sharp
        const width = canvas.clientWidth;
        const height = canvas.clientHeight;
        if (width && height && (canvas.width !== Math.floor(width * pixelRatio) || canvas.height !== Math.floor(height * pixelRatio))) {
          renderer.setSize(width, height, false);
          camera.aspect = width / height;
          camera.updateProjectionMatrix();
        }

        const BOUNCE = Math.sin(time / 5) / 3;
        const bounceWithMouseOffset = BOUNCE + mouse.y;

        sunMesh.position.lerp(new THREE.Vector3(sunMesh.x, sunMesh.y, bounceWithMouseOffset), SUN_LERP_SPEED);
        camera.position.lerp(new THREE.Vector3(-mouse.x + CAM_OFFSET_X, -bounceWithMouseOffset + CAM_OFFSET_Y, camera.position.z), CAMERA_LERP_SPEED);

        for (let [ringIndex, ring] of rings.entries()) {
          const ORBIT_LERP_SPEED = (0.005 * rings.length) / ((ringIndex + 1) * 2);
          ring.position.lerp(new THREE.Vector3(ring.x, ring.y, bounceWithMouseOffset), ORBIT_LERP_SPEED);
        }

        for (let planet of planets) {
          const { orbit, phase, speed } = planet.userData;
          const angle = time * speed + phase;
          planet.position.set(Math.cos(angle) * orbit, Math.sin(angle) * orbit, 0);
        }

        // slow breathing glow and a barely noticeable drift of the stars
        sunGlow.scale.setScalar(SUN_GLOW_SIZE + Math.sin(time * 0.8) * 0.2);
        stars.rotation.z = time * 0.004;

        camera.lookAt(new THREE.Vector3(sunMesh.position.x - 2, sunMesh.position.y + 1, sunMesh.position.z));
        renderer.render(scene, camera);
        requestAnimationFrame(render);
      }
      
      requestAnimationFrame(render);
    },
    animateJobTitle() {
      const index = Math.floor(Math.random() * (this.titleList.length - 1));

      // get title from list but dont include already selected title
      let selectedTitle = this.titleList.filter(el => el !== this.jobTitle)[index].split('');

      // set title to first character to keep up content spacing
      this.jobTitle = selectedTitle.shift();

      // animate title
      for(let i = 1; i < selectedTitle.length + 1; i++) {
        let interval = 50 * i;
        setTimeout(() => {
          this.jobTitle += selectedTitle.shift();
        }, interval);
      }

    }
  },
  mounted: function() {
    this.generateOrbitalScene();
    setInterval(() => this.animateJobTitle(), 5000)
  },
  data() {
    return {
      jobTitle: 'Web Developer',
      titleList: ['Software Engineer', 'Front-End Developer', 'Web Developer', 'Creative Developer', 'Software Developer', 'D&D Enthusiast', 'Character Illustrator', 'Full Stack Developer']
    }
  },
  head() {
    return {
      title: 'Seth Church | Web Developer',
      meta: [
        {
          hid: 'description',
          name: 'description',
          content: 'Hey There! I\'m a Creative Software Developer with a passion for designing and building applications. Looking to collab? Check out my portfolio and get in touch.'
        }
      ],
    }
  }
}
</script>

<style lang="scss" scoped>
  @import '~/assets/css/landing';
</style>