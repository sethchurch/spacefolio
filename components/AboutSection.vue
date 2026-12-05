<template>
    <div class="about">
      <SectionBody class="about__body" title="About Me">
        <!-- About Text -->

        <p>Hi, I'm Seth Church, a dedicated software engineer based in the United States. Currently working as a Full Stack developer.</p>
      
        <p>
          As a web developer with a strong passion for creating intuitive, fast, 
          and accessible applications, my approach development comes with a unique strategy. 
          By diving deep, beyond the surface of technologies, I ensure I am leveraging their full potential.
          With a foundation in both development and design, I'm dedicated to
          building experiences that are not only functional but also visually
          compelling.
        </p>

        <p>My Toolkit:</p>

        <!-- Skills Divider -->

        <ul class="about__skills">
          <SkillCard v-for="skill in skills" :icon="skill.icon" :name="skill.name" :key="skill.name"/>
        </ul> 

        <!-- Skills Divider End -->

        <!-- About Text -->
        <p>
          Are you looking to hire a developer? Looking to get something made? Need an opinion on a project? Don't hesitate to reach out to me on my 
          <nuxt-link class="about__link" to="/contact">contact page.</nuxt-link>
        </p>

      </SectionBody>

      <div class="about__planet">
        <AboutPlanet />
      </div>
      
    </div>
</template>

<style lang="scss" scoped>

  @import '~/assets/css/variables';
  @import '~/assets/css/keyframes';

  .about {
    display: flex;
    align-items: center;
    justify-content: space-between;
    width: 100%;
    gap: 5rem;

    &__body {
      flex: 150%;
    }

    &__link {
      color: $blue;
      text-decoration: none;
    }

    &__skills {
      list-style-type: none;
      display: flex;
      width: 100%;
      min-width: 100%;
      gap: 1rem;
      padding: 0;
      flex-wrap: wrap;
      margin: 3rem 0;
    }
    
    &__planet {
        vertical-align: middle;
        width: 100%;
        display: flex;
        justify-content: center;
        align-items: center;
    }
  }


  @media (max-width: 1300px) {
    .about {
      flex-direction: column-reverse;
      gap: 1rem;
      &__skills {
        justify-content: center;
        font-size: 0.9rem;
        gap: 0.9rem;
      }

      &__planet {
        width: 50%;
      }
    }
  }
</style>

<script>
export default {
  data: function() {
    return {
      skills: [
        { icon: 'devicon-javascript-plain', name: 'Javascript' },
        { icon: 'devicon-typescript-plain', name: 'Typescript'},
        { icon: 'devicon-docker-plain', name: 'Docker'},
        { icon: 'devicon-react-plain', name: 'React' },
        { icon: 'devicon-jest-plain', name: 'Jest' },
        { icon: 'devicon-mocha-plain', name: 'Mocha' },
        { icon: 'devicon-csharp-plain', name: 'C#' },
        { icon: 'devicon-nodejs-plain', name: 'Node.js' },
        { icon: 'devicon-express-original', name: 'Express.js' },
        { icon: 'devicon-mysql-plain', name: 'SQL' },
        { icon: 'devicon-html5-plain', name: 'HTML5' },
        { icon: 'devicon-css3-plain', name: 'CSS3' },
        { icon: 'devicon-sass-plain', name: 'Sass' },
        { icon: 'devicon-vuejs-plain', name: 'Vue.js' },
        { icon: 'devicon-python-plain', name: 'Python' },
        { icon: 'devicon-git-plain', name: 'Git' },
        { icon: 'devicon-graphql-plain', name: 'GraphQL' },
        { icon: 'devicon-mongodb-plain', name: 'MongoDB' },
        { icon: 'devicon-photoshop-plain', name: 'Photoshop' },
        { icon: 'devicon-illustrator-plain', name: 'Illustrator' },
        { icon: 'devicon-xd-plain', name: 'Adobe XD' },
      ]
    }
  },
  methods: {
    setupSkills() {
      const cards = document.querySelectorAll('.skill-card');
      cards.forEach(el => el.classList.add('skill-card--loading'));
    },
    addSkillsObserver() {
      const observer = new IntersectionObserver(entries => {
          for (const entry of entries) {
              if (entry.isIntersecting) {
                  this.clearSkills();
              }
          };
      });
      observer.observe(this.$el);
    },
    clearSkills() {
      const loadingCards = document.querySelectorAll('.skill-card--loading');
      loadingCards.forEach((el, i) => {
        setTimeout(() => {
          el.classList.remove('skill-card--loading');
        }, (100 * i) + 200);
      });
    }
  },
  mounted() {
   this.setupSkills();
   this.addSkillsObserver();
  }
}
</script>