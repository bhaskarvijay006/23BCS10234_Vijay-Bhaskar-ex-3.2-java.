# 23BCS10234_Vijay-Bhaskar-ex-3.2-java.


// MainApp.java
package com.app;

import java.util.Properties;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

import org.hibernate.Session;
import org.hibernate.SessionFactory;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.datasource.DriverManagerDataSource;
import org.springframework.orm.hibernate5.HibernateTransactionManager;
import org.springframework.orm.hibernate5.LocalSessionFactoryBean;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.annotation.EnableTransactionManagement;
import org.springframework.transaction.annotation.Transactional;

/**
 * Single-file Spring + Hibernate application demonstrating:
 * - Dependency Injection
 * - CRUD operations (Student entity)
 * - Transaction management (@Transactional)
 *
 * Put this file in package com.app and run MainApp.main(...)
 */
public class MainApp {

    // -------------------------
    // Entity
    // -------------------------
    @Entity
    @Table(name = "student")
    public static class Student {
        @Id
        @GeneratedValue(strategy = GenerationType.IDENTITY)
        private int id;
        private String name;
        private String course;

        public Student() {}

        public Student(String name, String course) {
            this.name = name;
            this.course = course;
        }

        public int getId() { return id; }
        public void setId(int id) { this.id = id; }

        public String getName() { return name; }
        public void setName(String name) { this.name = name; }

        public String getCourse() { return course; }
        public void setCourse(String course) { this.course = course; }

        @Override
        public String toString() {
            return "Student{id=" + id + ", name='" + name + '\'' + ", course='" + course + '\'' + '}';
        }
    }

    // -------------------------
    // DAO (uses SessionFactory)
    // -------------------------
    public static class StudentDAO {
        private SessionFactory sessionFactory;

        // Setter for injection
        public void setSessionFactory(SessionFactory sessionFactory) {
            this.sessionFactory = sessionFactory;
        }

        // Save (Create)
        @Transactional
        public void save(Student s) {
            Session session = sessionFactory.getCurrentSession();
            session.save(s);
            // id will be generated and set into s after flush/commit
            System.out.println("DAO: saved -> " + s);
        }

        // Read
        @Transactional(readOnly = true)
        public Student get(int id) {
            return sessionFactory.getCurrentSession().get(Student.class, id);
        }

        // Update
        @Transactional
        public void update(Student s) {
            sessionFactory.getCurrentSession().update(s);
            System.out.println("DAO: updated -> " + s);
        }

        // Delete
        @Transactional
        public void delete(int id) {
            Session session = sessionFactory.getCurrentSession();
            Student s = session.get(Student.class, id);
            if (s != null) {
                session.delete(s);
                System.out.println("DAO: deleted -> " + s);
            } else {
                System.out.println("DAO: no record found for id " + id);
            }
        }
    }

    // -------------------------
    // Service (business layer)
    // -------------------------
    public static class StudentService {
        private final StudentDAO dao;

        // Constructor injection
        public StudentService(StudentDAO dao) {
            this.dao = dao;
        }

        public void addStudent(String name, String course) {
            Student s = new Student(name, course);
            dao.save(s);
            System.out.println("Service: added student with id (may be 0 until commit) -> " + s.getId());
        }

        public Student getStudent(int id) {
            return dao.get(id);
        }

        public void modifyStudent(int id, String newName, String newCourse) {
            Student s = dao.get(id);
            if (s != null) {
                s.setName(newName);
                s.setCourse(newCourse);
                dao.update(s);
            } else {
                System.out.println("Service: cannot modify, no student with id " + id);
            }
        }

        public void removeStudent(int id) {
            dao.delete(id);
        }
    }

    // -------------------------
    // Spring Configuration (DataSource, SessionFactory, TxManager, beans)
    // -------------------------
    @Configuration
    @EnableTransactionManagement
    public static class AppConfig {

        // TODO: change these to your DB values
        private static final String DB_URL  = "jdbc:mysql://localhost:3306/pblj?serverTimezone=UTC";
        private static final String DB_USER = "root";
        private static final String DB_PASS = "1234";

        @Bean
        public DriverManagerDataSource dataSource() {
            DriverManagerDataSource ds = new DriverManagerDataSource();
            ds.setDriverClassName("com.mysql.cj.jdbc.Driver");
            ds.setUrl(DB_URL);
            ds.setUsername(DB_USER);
            ds.setPassword(DB_PASS);
            return ds;
        }

        @Bean
        public LocalSessionFactoryBean sessionFactory() {
            LocalSessionFactoryBean lsf = new LocalSessionFactoryBean();
            lsf.setDataSource(dataSource());
            // register annotated entity classes
            lsf.setAnnotatedClasses(Student.class);

            Properties props = new Properties();
            props.put("hibernate.dialect", "org.hibernate.dialect.MySQL8Dialect");
            props.put("hibernate.show_sql", "true");
            props.put("hibernate.format_sql", "true");
            // update schema automatically (use 'validate' or remove for production)
            props.put("hibernate.hbm2ddl.auto", "update");

            lsf.setHibernateProperties(props);
            return lsf;
        }

        @Bean
        public PlatformTransactionManager txManager(LocalSessionFactoryBean sessionFactoryBean) {
            // sessionFactoryBean.getObject() returns the built SessionFactory
            return new HibernateTransactionManager(sessionFactoryBean.getObject());
        }

        // DAO bean with SessionFactory injected
        @Bean
        public StudentDAO studentDAO(LocalSessionFactoryBean sessionFactoryBean) {
            StudentDAO dao = new StudentDAO();
            dao.setSessionFactory(sessionFactoryBean.getObject());
            return dao;
        }

        // Service bean with DAO injected
        @Bean
        public StudentService studentService(StudentDAO dao) {
            return new StudentService(dao);
        }
    }

    // -------------------------
    // Main - demonstration of CRUD
    // -------------------------
    public static void main(String[] args) throws InterruptedException {
        AnnotationConfigApplicationContext ctx =
                new AnnotationConfigApplicationContext(AppConfig.class);

        try {
            StudentService service = ctx.getBean(StudentService.class);

            System.out.println("\n--- CREATE ---");
            service.addStudent("Vijay Bhaskar", "Spring & Hibernate");

            // Sleep briefly to allow transaction commit logging to show clearly
            Thread.sleep(500);

            System.out.println("\n--- READ (id=1) ---");
            Student s1 = service.getStudent(1);
            System.out.println("Main: fetched -> " + s1);

            System.out.println("\n--- UPDATE (id=1) ---");
            service.modifyStudent(1, "Vijay B.", "Advanced Java");
            Thread.sleep(300);
            System.out.println("Main: after update -> " + service.getStudent(1));

            System.out.println("\n--- DELETE (id=1) ---");
            service.removeStudent(1);
            Thread.sleep(300);
            System.out.println("Main: after delete -> " + service.getStudent(1));

        } finally {
            ctx.close();
        }
    }
}
