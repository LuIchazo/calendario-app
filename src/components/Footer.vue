<template>
  <footer :class="['footer', themeClass]">
    <div class="footer-container">
      <p>&copy; {{ currentYear }} MyScheduler - Proyecto TecWeb</p>
    </div>
  </footer>
</template>

<script>
import { themeService } from '@/services/themeService';

export default {
  name: 'AppFooter',
  data() {
    return {
      currentTheme: 'soft'
    };
  },
  computed: {
    currentYear() {
      return new Date().getFullYear();
    },
    themeClass() {
      return `footer-${this.currentTheme}`;
    }
  },
  mounted() {
    // Obtener el tema actual del servicio
    this.currentTheme = themeService.getCurrentTheme();
    
    // Crear un watcher para detectar cambios en el tema
    this.themeWatcher = setInterval(() => {
      const newTheme = themeService.getCurrentTheme();
      if (newTheme !== this.currentTheme) {
        this.currentTheme = newTheme;
      }
    }, 100); // Verificar cada 100ms
  },
  beforeUnmount() {
    // Limpiar el watcher
    if (this.themeWatcher) {
      clearInterval(this.themeWatcher);
    }
  }
}
</script>

<style lang="scss" scoped>
.footer {
  padding: 15px 0;
  margin-top: auto;
  transition: background-color 0.3s ease, color 0.3s ease;
  
  .footer-container {
    max-width: 1200px;
    margin: 0 auto;
    padding: 0 20px;
    text-align: center;
    
    p {
      margin: 0;
    }
  }
}

// Tema suave (soft - Strawberry Blush)
.footer-soft {
  background-color: #F28BA8;
  color: white;
}

// Tema coral
.footer-coral {
  background-color: #FF8A95;
  color: white;
}

// Tema durazno (peach)
.footer-peach {
  background-color: #FFAB91;
  color: #37474F;
}

// Tema lavanda
.footer-lavender {
  background-color: #CE93D8;
  color: white;
}

// Tema menta
.footer-mint {
  background-color: #A5D6A7;
  color: #2E7D32;
}

// Tema cielo
.footer-sky {
  background-color: #90CAF9;
  color: #1565C0;
}

// Responsivo para pantallas pequeñas
@media (max-width: 768px) {
  .footer {
    padding: 12px 0;
    
    .footer-container {
      padding: 0 15px;
      
      p {
        font-size: 14px;
      }
    }
  }
}

@media (max-width: 480px) {
  .footer {
    padding: 10px 0;
    
    .footer-container {
      padding: 0 10px;
      
      p {
        font-size: 12px;
      }
    }
  }
}
</style>