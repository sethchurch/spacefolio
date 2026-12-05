<template>
  <main class="work">
    <SectionBody class="work__header" title="My Work">
      <p>
        Here's a list of projects I've worked on over the years. I'm proficent
        in many different stacks and technologies.
      </p>
    </SectionBody>

    <div class="work__wrapper">
      <div class="work__trail">
        <div class="work__ship">
          <img src="/ship.svg" alt="A space ship!" />
        </div>
      </div>

      <section class="work__portfolio-container">
        <PortfolioDisplay
          :skills="['Next.js', 'React', 'TailwindCSS', 'OpenAI']"
          title="Project Spellbook"
          desc="Project Spellbook is a full-stack web application designed to enhance the Dungeons & Dragons experience by simplifying character creation. Utilizing OpenAI's language model, it offers intelligent feature suggestions, allowing players to generate and store characters with efficiency."
          imgSrc="/projectSpellbook.png"
          gitLink="https://project-spellbook.vercel.app/"
        />

        <PortfolioDisplay
          :skills="['Xamarin', 'C#', 'SQLite']"
          title="Course Tracker Mobile"
          desc="A native android application developed in C# using the Xamarin Forms framework and designed to aid students to track their courses for a term and keep an eye on any upcoming due dates. It utilizes an SQLite database to store and organize user-relevant data and an interface that was written in XAML."
          imgSrc="/courseTracker.png"
          gitLink="https://github.com/sethchurch/Course-Tracker-Mobile"
        />

        <PortfolioDisplay
          :skills="['Discord.JS', 'Javascript', 'MongoDB']"
          title="Torchbearer Armory Bot"
          desc="A Discord.JS application designed to maintain and organize inventory for a Dungeon and Dragons community server. Programmed entirely in vanilla javascript and hosted on Netlify with a MongoDB database hosted on mLab."
          imgSrc="/armory.png"
          gitLink="https://github.com/sethchurch/discord-armory-5e"
        />

        <PortfolioDisplay
          :skills="['Vue.JS', 'SASS', 'GraphQL']"
          title="Community Leaderboard"
          desc="A Leaderboard web app which was developed to track and display scores from a community game server. Designed in Illustrator and implemented in Vue.JS, it interfaces a GraphQL API to pull and display the latest information about the players."
          imgSrc="https://i.imgur.com/vbsylK9.png"
          gitLink="https://github.com/sethchurch/bb-leaderboards"
        />

        <PortfolioDisplay
          :skills="['MySQL', 'C#', 'Visual Studio']"
          title="Client Scheduler"
          desc="A C# scheduler application designed to manage multiple customers and their associated appointments."
          imgSrc="/schedule.png"
          gitLink="https://github.com/sethchurch/Client-Scheduler"
        />

        <PortfolioDisplay
          :skills="['Node.JS', 'Pug', 'MongoDB']"
          title="Shouter"
          desc="Social media platform inspired by twitter built on NodeJS with the Express framework."
          imgSrc="https://i.imgur.com/Ei1617F.png"
          gitLink="https://github.com/sethchurch/Shouter"
        />
      </section>
    </div>
  </main>
</template>

<script>
export default {
  name: "WorkPage",
  head: {
    title: "Seth Church | My Work",
    meta: [
      {
        hid: "description",
        name: "description",
        content:
          "Take a look around my work page. I've worked on all kinds of projects over the years..",
      },
    ],
  },
  methods: {
    bindShipToScrollOffset() {
      const ship = document.querySelector(".work__ship");

      const trail = ship.parentElement;
      const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;

      let lastTop = ship.offsetTop;
      let emitter = null;

      // drop an exhaust particle at the ship's tail for as long as it keeps moving
      const emitParticle = () => {
        const top = ship.offsetTop;
        if (top === lastTop) {
          clearInterval(emitter);
          emitter = null;
          return;
        }
        // tail sits 26% from the leading edge of the ship art, on the side it's moving away from
        const tailOffset = ship.offsetHeight * (top < lastTop ? 0.74 : 0.26);
        lastTop = top;

        const particle = document.createElement("span");
        particle.className = "work__particle";
        particle.style.top = `${top + tailOffset}px`;
        particle.style.setProperty("--drift", `${(Math.random() - 0.5) * 1.5}rem`);
        particle.addEventListener("animationend", () => particle.remove());
        trail.appendChild(particle);
      };

      window.addEventListener("scroll", () => {
        if (!emitter && !reduceMotion) emitter = setInterval(emitParticle, 80);

        const offset =
          window.scrollY / (document.body.offsetHeight - window.innerHeight);
        // scroll only sets the target; the ship faces whichever way it has to travel
        // to get there from where it is right now (art points down by default)
        const targetTop = offset * 0.9 * trail.offsetHeight;
        const currentTop = ship.offsetTop;
        if (Math.abs(targetTop - currentTop) >= 1) {
          ship.style.transform = `rotate(${targetTop < currentTop ? 180 : 0}deg)`;
        }
        ship.style.top = `${offset * 90}%`;
      });
    },
  },
  mounted: function () {
    this.bindShipToScrollOffset();
  },
};
</script>

<style lang="scss" scoped>
@import "~/assets/css/work";
</style>
